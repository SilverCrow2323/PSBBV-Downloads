# Roadmap — PSBBV Downloads

## M0 — Contract foundation
- [x] Define node ownership and its boundary with PSBBV Core.
- [x] Add a versioned node manifest and pinned schema copy.
- [x] Validate the manifest and reject malformed contract fixtures.
- [x] Add identity/readiness regression tests.

## M1 — Portable domain model
- [ ] Define typed records, state transitions and error taxonomy for downloads.
- [ ] Add fixture-driven tests for malformed input, cancellation and partial failure.
- [ ] Add path/URL validation, bounded reads and integrity checks where applicable.

## M2 — Safe Vita adapter
- [ ] Implement the built-in node against the current Core Node API.
- [ ] Add VitaSDK cross-build and VPK inspection gates.
- [ ] Make long-running work cancellable and keep the UI thread responsive.
- [ ] Require explicit confirmation for destructive operations and preserve rollback state.

## M3 — Physical qualification
- [ ] Test low-storage, interrupted operation, suspend/resume and recovery on physical Vita hardware.
- [ ] Verify logs and exports do not contain credentials or device identifiers.
- [ ] Promote manifest availability from planned only after acceptance evidence exists.

## Acceptance
Manifest identity/schema pass; domain capabilities and permissions are least-privilege; host tests cover invalid input and failure paths; VitaSDK builds; physical behavior is recorded separately from CI. No credentials, copyrighted payloads or unsupported privileged operations are shipped.

## Release target
Remain at the current 0.1.0 / planned baseline until the portable model, Vita adapter and device recovery gates are complete.

## Evening integration evidence — 2026-11-28

- Verified [Downloads node validation #46124458763](https://github.com/SilverCrow2323/PSBBV-Downloads/actions/runs/46124458763); transfer completion host tests passed in [run #45844581112](https://github.com/SilverCrow2323/PSBBV-Downloads/actions/runs/45844581112).
- Remaining gate: integrate transfer lifecycle/progress with Core and test interrupted/resumed transfers on Vita storage.

## Release readiness verification — 2026-11-28

- Workflow evidence: https://github.com/SilverCrow2323/PSBBV-Downloads/actions/runs/46179983669.
- The node-identity contract passed on `2abf4f5`. No real download, checksum verification against a remote source or interrupted-transfer recovery on Vita is implied.


## Core contract v1 synchronization — 2026-11-29

- Linked the Downloads node to PSBBV Core's versioned manifest/lifecycle contract.
- Added identity regression coverage for manifest schema version, Core API version and node semantic version. The pinned schema remains byte-identical to the Core contract copy; transfer cancellation, payload integrity and physical Vita storage behavior remain separate gates.

## 2026-12-01 — node capability and permission boundary

- [x] Document the exact Core/node ownership boundary and the current least-privilege permission allowlist.
- [x] Add a host test for node identity, Vita built-in target, unique capabilities, domain-scoped capability names and reviewed permission scope.
- [x] Run the boundary test in the node's manifest validation workflow.
- [ ] Implement and qualify the built-in Core adapter; keep availability planned until VitaSDK and physical Vita evidence exists.

## 2026-12-01 — federated schema snapshot lock

- [x] Pin the local manifest schema to the shared Core Git blob 847b0c44fb8a36c7f6d7f35db7d0e6d92de5477f.
- [x] Add a host regression that fails if this repository's schema copy drifts from the coordinated snapshot.
- [ ] Update Core and all six nodes together for any future schema revision; keep manifest, API and implementation versions distinct.


## 2026-12-02 — coordinated PSBBV schema snapshot

- [x] Record the coordinated v1 schema snapshot shared by Core and all six capability nodes (Git blob SHA-1: `847b0c44fb8a36c7f6d7f35db7d0e6d92de5477f`).
- [x] Add a standard-library regression test that computes the Git blob identity from the checked-in bytes and fails on local schema drift.
- [ ] When the schema changes, update Core and all six node copies and their expected snapshot digest in one reviewed integration cycle.
- [ ] Complete runtime registration and physical Vita validation separately; schema parity does not prove node implementation readiness.
