# PSBBV Downloads — Integration Contract

## Ownership boundary

Downloads owns asynchronous transfer jobs, queue state, safe destination validation, integrity checks and atomic finalization. Core owns global operation presentation and node lifecycle; Network supplies the shared request transport. Every job must be cancellable and bounded. Reject path traversal and symlink escapes, write to a temporary file, verify supplied checksums, and never overwrite user data without confirmation. Acceptance covers interrupted transfers, truncated payloads, checksum mismatch, low storage and network loss.

## Host contract

- Node manifest: `psbbv-node.json`, manifest version 1, Node API `1.0`.
- Runtime: built-in native node; no script runtime or dynamic third-party module loading.
- Capabilities are namespaced under `downloads.*`; only explicitly declared permissions may be requested.
- Core decides whether the node is registered, visible, enabled and allowed to perform an operation.
- Node code reports typed results and errors; it must not change global focus or terminate the shell directly.

## Release gates

1. The repository manifest passes the pinned Core JSON Schema and its repository-specific identity checks.
2. Host-side tests cover valid and invalid input, failure paths and bounded resource use.
3. VitaSDK build succeeds with the documented toolchain.
4. Device validation is recorded separately from host CI; no hardware claim may be inferred from a passing host test.
5. The README and roadmap describe implemented behavior separately from planned capability.

## Change coordination

When the Core Node API or manifest schema changes, update the pinned schema here and in the other PSBBV node repositories in the same coordinated change set. Do not silently widen permissions or reuse another node's capability namespace.
