# `ce-agent-mesh-blood` (`cell:ce.agent_mesh@1.0.0`)

Pure Blood `0.0.26` admission, 5-hop Ed25519 capability attenuation, instant cascading revocation, raw-port/loopback denial, and 4-lock hardware passkey firewall for **CE-Net Agent Mesh ("Tailscale for Agents")**.

- **Capability URI:** `ce://agent-mesh`
- **Standard:** `docs/TAILSCALE-FOR-AGENTS-1.0.md` (`TAILSCALE-FOR-AGENTS-1.0`, `TRANA-CAP-CONTENT-1.0`)
- **License:** `MIT OR Apache-2.0`

## Verify on an Admitted Linux Worker

```bash
blood check
blood lint
blood test --engine vm
blood build --release --opt 2 --lto off -o ~/.local/bin/ce-agent-mesh-core
ce-agent-mesh-core health
ce-agent-mesh-core self-check
```

## 1-Command Agent Onboarding

```sh
sh scripts/ce-agent-join.sh --agent my-bot --framework claude --org acme-labs --overlay ce-scale
```
