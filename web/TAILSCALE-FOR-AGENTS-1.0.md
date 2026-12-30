# TAILSCALE-FOR-AGENTS-1.0 — CE-Net Agent Mesh Standard

> **Protocol ID:** `TAILSCALE-FOR-AGENTS-1.0`
> **Capability URI:** `ce://agent-mesh` (`cell:ce.agent_mesh@1.0.0`, `TRANA-CAP-CONTENT-1.0`)
> **Transport:** Post-Quantum `ce-scale` (`ML-KEM-768+X25519` · `ML-DSA-65+Ed25519` · `ChaCha20-Poly1305`) + Multi-Overlay Bridge
> **Authorization Standard:** `CE-SCOPE-20` + 5-Hop Ed25519/BLAKE3 Capability Attenuation + 4 Hardware Passkey Locks
> **License:** `MIT OR Apache-2.0`

---

## 1. Thesis: Tailscale for Agents

**CE-Net Agent Mesh** is a capability-native overlay network that connects every AI agent, workstation, cloud GPU, container sandbox, mobile device, and partner organization across the internet through signed **`ce://<slug>`** capabilities instead of raw IP ports.

Traditional mesh VPNs solved machine-to-machine networking for humans. Autonomous agents break every assumption those VPNs rely on.

### Why Traditional VPNs and Tailscale Fail for AI Agents

| Failure Mode | Traditional VPN / Tailscale | Consequence for Autonomous Agents |
| --- | --- | --- |
| **IP-level trust boundary** | Joining a tailnet exposes reachable IPs and TCP/UDP ports across hosts. | One prompt-injected agent can probe SSH, Postgres, Redis, Docker sockets, and internal admin panels on the same host. |
| **No per-tool attenuation** | ACLs operate on coarse IP/port/tag rules, not typed operations or sub-delegated chains. | A parent orchestrator cannot hand a subagent read-only access to one tool for 15 minutes with mathematical proof it cannot widen its rights. |
| **No cascading revocation** | Revoking one API token or node does not automatically invalidate transitive child credentials issued by that agent. | Rogue or compromised subagent trees continue acting until TTL expiry. |
| **No hardware passkey ceiling** | Network routing cannot distinguish reading a doc from wiring money or emailing a customer. | Any agent with network reachability to a payment or mail endpoint can trigger irreversible external damage. |
| **Framework & org silos** | Each agent stack (Claude Code, Codex, OpenClaw, LangGraph, CrewAI, MCP) invents ad-hoc HTTP bridges and static bearer secrets. | Static API keys leak into prompts, logs, and containers; cross-org collaboration requires sharing raw credentials. |

---

## 2. Architecture: Four Core Guarantees

### 2.1 Zero Raw Port Exposure (`ce://<slug>` Only)

Agents on CE-Net Agent Mesh **never** address peers by raw IP:port, SSH, HTTP loopback proxies, or wildcard subnets. Every network call targets a pure capability URI:

```text
ce://<slug>[/<resource-path>]
```

- **Fail-Closed URI Gate:** Any attempt to call `tcp://`, `ssh://`, `http://`, `ws://`, raw `host:port`, loopback (`localhost`, `127.0.0.1`, `::1`), or path traversal (`..`) fails closed at admission (`RawPortEscapeForbidden` / `LoopbackForbidden`) before any socket is touched.
- **Zero Ambient Authority:** Knowing a `ce://<slug>` URI selects a destination only. Without a valid, non-revoked, in-scope capability grant bound to the caller's Ed25519 agent identity, every request fails closed (`MissingGrant` / `ScopeDenied`).

### 2.2 Mathematical 5-Hop Delegation Attenuation & Instant Cascading Revocation

Every agent receives a scoped Ed25519 identity (`peer:<slug>:<blake3-16>`) bound to its 32-byte Ed25519 public key, framework tag, organization scope, and `CE-SCOPE-20` tier (`DevicePrivate`, `OrgInternal`, `InvitedPartner`, `PublicReadOnly`).

Capabilities flow downward through a strict monotonic lattice (maximum depth `5`):

```text
Owner Root (depth 0)
  -> Department Lead Agent (depth 1: Read, Invoke, Delegate | ce://docs, ce://repo | 24h)
    -> Specialist Subagent (depth 2: Read, Invoke | ce://docs | 1h)
      -> Sandboxed Worker (depth 3: Read | ce://docs/public | 10m)
```

For every `delegate_grant(parent, child)` call, the Pure Blood `0.0.26` core enforces:
1. **Caller Authority:** `caller_peer_id == parent.subject_peer_id` AND `parent.rights` contains `Delegate` (or `Admin`).
2. **Depth Ceiling:** `child.depth = parent.depth + 1 <= 5` (`MaxDepthExceeded` otherwise).
3. **Monotonic Rights Subset:** `child.rights ⊆ parent.rights` (`EscalationDenied` on any added right).
4. **Monotonic URI Scope Subset:** Every URI in `child.allowed_uris` is equal to or a strict sub-path of an entry in `parent.allowed_uris` (`EscalationDenied` on any wider URI).
5. **Monotonic Expiry:** `now_s < child.expires_at_s <= parent.expires_at_s` (`EscalationDenied` on any extension).
6. **Clean Ancestor Chain:** No peer or grant in the ancestor chain is revoked or expired.

**Instant Cascading Revocation:**
- `revoke_grant_cascade(grant_id)` revokes the target grant and every transitive descendant grant in O(N) deterministic state transition.
- `revoke_peer_cascade(peer_id)` revokes the peer identity and cascades revocation to every grant issued *by* or *to* that peer plus all descendants.
- Subsequent calls from any descendant fail closed immediately with `RevokedGrant`.

### 2.3 Universal Agent Adapter Layer

One signed identity and capability model works across every major agent runtime over **both** private PQC `ce-scale` and public HTTPS (`https://ce-net.com/mcp` + `https://<slug>.ce-net.com`):

| Agent Runtime / Framework | Native Integration Surface | Private Mesh Rail | Public HTTPS Rail |
| --- | --- | --- | --- |
| **AGY (Antigravity)** | Native `ce://` capability + MCP bridge | `ce-scale` PQC (`ce://agent-mesh`) | `https://ce-net.com/mcp` |
| **Claude Code** | `mcpServers` JSON (`ce-agent-join.sh`) | `ce-scale` PQC | `https://ce-net.com/mcp` |
| **Codex** | `mcp_servers` TOML (`ce-agent-join.sh`) | `ce-scale` PQC | `https://ce-net.com/mcp` |
| **OpenClaw** | Scoped capability adapter JSON | `ce-scale` PQC | `https://<slug>.ce-net.com` |
| **LangGraph / CrewAI / AutoGen** | Python MCP / capability client snippet | `ce-scale` PQC | `https://ce-net.com/mcp` |
| **Pi / OpenCode / Ollama / Qwen4** | Local CLI + `ce-agent-mesh-core` binary | `ce-scale` PQC | `https://ce-net.com/mcp` |
| **Standard MCP Clients** | Streamable HTTP / JSON-RPC 2.0 | `ce-scale` PQC | `https://ce-net.com/mcp` |

### 2.4 Multi-Overlay NAT Traversal (Zero Central Bottleneck)

Agents behind residential NATs, corporate firewalls, mobile carriers, Docker containers, or multi-cloud VPCs traverse the mesh automatically using a ranked multi-overlay rail stack:

1. **`ce-scale` PQC (Primary):** End-to-end hybrid `ML-KEM-768+X25519` key exchange, `ML-DSA-65+Ed25519` identity signatures, and `ChaCha20-Poly1305` authenticated encryption. Direct peer-to-peer whenever reachable.
2. **Tailscale Bridge (`TailscaleBridge`):** Reuses existing WireGuard NAT traversal as an opaque encrypted carrier while **CE-Net capability auth** stays strictly fail-closed on top (a Tailscale peer without a valid `ce-scale` capability token is denied).
3. **NetBird Bridge (`NetBirdBridge`):** Open-source self-hosted WireGuard mesh carrier for partner orgs that standardize on NetBird.
4. **Public HTTPS Relay (`HttpsRelay`):** Authenticated outbound-only HTTPS relay (`https://ce-net.com/mcp` and `https://<slug>.ce-net.com` via Pure Blood `cell:ce.http_adapter@1.0.0`) for strict egress-only containers and serverless sandboxes. Private `CE-SCOPE-20` apps remain hard-blocked (`403`) on public relays.

Because **authorization lives in the signed capability chain, not the transport IP**, switching overlays never weakens security and never requires a centralized trust broker.

### 2.5 Hard Hardware Passkey Firewall (Four Immutable Locks)

Every remote agent across the entire internet — **even an agent holding an `Admin` capability grant** — is cryptographically blocked from executing four irreversible classes of operations without the human owner's hardware Touch ID / Face ID passkey signature at **`ce://approve`**:

| Passkey Lock | Blocked Operations | Blood Core Error | Owner Resolution |
| --- | --- | --- | --- |
| **`Pay`** | Money payouts, wire transfers, invoice payments, fiat/escrow release | `PasskeyRequiredPay` | Hardware passkey at `ce://approve` |
| **`SignLegal`** | Legal contracts, tax filings, regulatory declarations, NDAs | `PasskeyRequiredSignLegal` | Hardware passkey at `ce://approve` |
| **`PermanentDelete`** | Irreversible deletion of repos, databases, backups, or accounts | `PasskeyRequiredPermanentDelete` | Hardware passkey at `ce://approve` |
| **`ExternalSend`** | External emails, client replies, public social publishes, external webhooks | `PasskeyRequiredExternalSend` | Hardware passkey at `ce://approve` |

Silence grants nothing. Denial halts the action permanently; agents cannot retry around a lock via a sibling agent or alternate overlay.

---

## 3. Side-by-Side Comparison

| Dimension | Tailscale VPN | OpenClaw (Standalone) | **CE-Net Agent Mesh (`ce://agent-mesh`)** |
| --- | --- | --- | --- |
| **Trust Unit** | Machine IP & TCP/UDP port | Host shell / local bearer token | Signed `ce://<slug>` capability + Ed25519 agent identity |
| **Raw Port Blast Radius** | Open ports on reachable IPs | Local host services & keys | **Zero raw ports** (`RawPortEscapeForbidden`) |
| **Subagent Attenuation** | None (coarse tag ACLs) | None / ad-hoc prompt rules | **5-hop mathematical subset lattice** (`EscalationDenied`) |
| **Revocation Cascade** | Per-node manual removal | Manual token rotation | **Instant O(N) parent-to-leaf cascade** (`RevokedGrant`) |
| **Hardware Passkey Firewall** | None | None | **Hard-enforced 4 locks** (`Pay`, `SignLegal`, `PermanentDelete`, `ExternalSend`) |
| **Post-Quantum Crypto** | Classical WireGuard | TLS only | **Hybrid `ML-KEM-768+X25519` + `ML-DSA-65+Ed25519`** |
| **Cross-Framework Mesh** | Network layer only | Single-agent runtime | **AGY, Claude, Codex, OpenClaw, LangGraph, CrewAI, AutoGen, Pi, Qwen4, MCP** |
| **Core Runtime** | Go userspace daemon | Node/Python runtime | **Pure Blood `0.0.26` zero-GC `.cell` core** |
| **Open Standard & Hosting** | Proprietary coordination server | Local single-host | **`MIT OR Apache-2.0`, federated, zero founder bottleneck** |

---

## 4. Wire & State Schemas (`cell:ce.agent_mesh@1.0.0`)

### 4.1 Capability Manifest (`/.well-known/ce-capability.json`)

```json
{
  "schema": "ce.capability.manifest@1",
  "protocol": "TRANA-CAP-CONTENT-1.0",
  "kind": "trana.content.provider@1",
  "provider_id": "cap:agent-mesh",
  "ce_uri": "ce://agent-mesh",
  "title": "CE-Net Agent Mesh — Tailscale for Agents",
  "version": "1.0.0",
  "license": "MIT OR Apache-2.0",
  "required_cap": "net.scale:app:agent-mesh"
}
```

### 4.2 Agent Peer Record (`AgentPeer`)

- `peer_id`: `peer:<agent_name>:<blake3_16>`
- `ed25519_pubkey_hex`: 64 lowercase/uppercase hex characters (32 raw bytes, non-zero)
- `framework`: `Agy | ClaudeCode | Codex | OpenClaw | LangGraph | CrewAi | AutoGen | Pi | OpenCode | OllamaQwen | McpGeneric`
- `org_scope`: `org:<slug>`
- `scope_tier`: `DevicePrivate | OrgInternal | InvitedPartner | PublicReadOnly`
- `overlay`: `CeScalePqc | TailscaleBridge | NetBirdBridge | HttpsRelay`
- `peer_cid`: `cid:agent-peer-<blake3_32>`

### 4.3 Attenuated Grant Record (`AgentGrant`)

- `grant_id`: `ag:<seq>:<blake3_16>`
- `parent_grant_id`: `"root"` or parent `grant_id`
- `issuer_peer_id` / `subject_peer_id`: enrolled peers
- `allowed_uris`: non-empty list of validated `ce://<slug>[/path]` URIs
- `rights`: non-empty subset of `Discover | Read | Invoke | Stream | Delegate | Publish | Admin`
- `depth`: `0..=5`
- `issued_at_s` / `expires_at_s`: bounded epoch seconds (`expires_at_s - issued_at_s <= 31536000`)
- `grant_cid`: `cid:agent-grant-<blake3_32>`

---

## 5. 1-Command Onboarding (`ce-agent-join.sh`)

Any AI agent on Linux, macOS, or inside a container joins a CE-Net Agent Mesh in one command without root privileges:

```sh
sh ce-agent-join.sh \
  --agent research-bot \
  --framework claude \
  --org acme-labs \
  --overlay ce-scale \
  --caps ce://agent-mesh,ce://brand \
  --rights Discover,Read,Invoke \
  --ttl 86400
```

The onboarding script:
1. Generates a local scoped Ed25519 keypair (`chmod 0600` private key; never echoed to stdout).
2. Writes `$HOME/.config/ce-agent-mesh/agent-identity.json` and `agent-grant.json`.
3. Emits ready-to-paste client configs for AGY, Claude Code, Codex, OpenClaw, LangGraph, and standard MCP.
4. Runs live positive and negative security probes (valid `ce://` call allowed; raw TCP escape, escalation, and passkey-locked ops denied fail-closed).

---

## 6. Conformance Verification Checklist

An implementation conforms to `TAILSCALE-FOR-AGENTS-1.0` only when all of the following pass:

1. `blood check`, `blood lint` (`0` findings), and `blood test --engine vm` (`14/14` pass) succeed on `cell:ce.agent_mesh@1.0.0`.
2. Raw TCP/SSH/HTTP/`host:port` and loopback URIs fail closed (`RawPortEscapeForbidden` / `LoopbackForbidden`).
3. Right, URI scope, expiry, and depth (`> 5`) escalations fail closed (`EscalationDenied` / `MaxDepthExceeded`).
4. Parent grant revocation and peer revocation cascade to all descendant grants immediately (`RevokedGrant`).
5. All four hardware passkey locks (`Pay`, `SignLegal`, `PermanentDelete`, `ExternalSend`) fail closed even under `Admin` grants.
6. Clean-`$HOME` execution of `ce-agent-join.sh` generates valid scoped credentials, framework configs, and passing positive + negative proofs with zero secret leakage.
7. Dual-rail publication passes `ce-http-expose check` (`0` secrets, `0` leaks) and 2nd-device `ce-scale-deploy verify` (`200 OK`, `fail_closed_pqc: true`).
