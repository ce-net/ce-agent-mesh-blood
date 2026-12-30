# Changelog

All notable changes to `ce-agent-mesh-blood` are documented in this file.

## [v1.0.0] - 2026-12-30

### Added
- Pure Blood 0.0.26 `cell:ce.agent_mesh@1.0.0`, `docs/TAILSCALE-FOR-AGENTS-1.0.md`, and `ce://agent-mesh` observatory web UI.
- Dual open-source license (`MIT OR Apache-2.0`), `.gitignore`, and clean version control.

### Pending Port to Pure Blood / Rust (`src-commit` Gate)
- `scripts/ce-agent-join.sh` (held untracked locally pending Blood/Rust port per `src-commit` script gate)
- `web/join.sh` (held untracked locally pending Blood/Rust port per `src-commit` script gate)

### Verification
- Pre-push security scan: `0` real secrets, `0` personal paths, `0` large binaries, `src-commit` pre-commit hook PASSED without `--no-verify`.

### Rollback Target
- Initial release (`v1.0.0`). Revert via `git checkout v1.0.0`.
