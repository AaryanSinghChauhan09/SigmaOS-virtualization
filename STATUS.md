# SigmaOS-virtualization — Status, Connections & AI Agent Development Rules

> **Last Inspected:** 2026-12-08 | **Component ID:** `sigmaos-virtualization` | **License:** `GPL-3.0-or-later`

## 1. Current Working Status

- **Description:** Virtualization — libvirt/qemu-img wrapper: domain list/info/lifecycle, disk create/resize/info, snapshots.
- **Working State:** **Implemented (Tests Missing/Unverified)**
- **Component Metadata:** Name `sigmaos-virtualization` · Version `0.1.0` · Kind `system_tool` · Category `sigmaos`
- **Declared Maturity:** `Stable` | **Active Registry (`COMPONENTS-ACTIVE.toml`):** Yes
- **Test Evidence:** bash -n clean; stop->shutdown mapping fixed; usage paths verified
- **Next Milestone:** Tracked under `## What's next` below
- **Primary Language & Build:** `Shell / Config` (no build manifest)
- **Codebase Footprint:** 1 source file(s), 58 non-empty LOC, 0 dedicated test file(s), Unit/Inline Tests: No
- **CI Workflows:** `ci.yml`
- **Git State:** Branch `main` · Remote `https://github.com/AaryanSinghChauhan09/SigmaOS-virtualization.git` · Last Commit: `65cd5b1 (2026-12-07) ci: add least-privilege permissions, concurrency, timeout` · Dirty Paths: 2

## 2. Connection Status (SigmaOS Fleet Interconnectivity)

- **Provides:** `virtualization`
- **Consolidation / Suite Status:** Standalone (not part of a consolidated suite in `CONSOLIDATION.toml`)
- **Fleet Control Plane (`SigmaOS`):** `tools-sigmaos.sh` Present · `AGENTS.md` Present · `COMPONENTS.toml` Registered
- **GitHub Wiki Staging (`wiki/`):** Present & Clean
- **Reverse Dependents (0):** None
- **Declared Dependencies (1, 0 unresolved):**
- `SigmaOS-system` -> Resolved to sibling `SigmaOS-system` (Maturity: `Implemented`, LOC: 535)

## 3. AI Agent Rules for Future Development

### 3.1 Core SigmaOS Engineering Rules (Mandatory)

- **No Demo & No Stub:** Every scaffold or placeholder must be upgraded to real, tested, production-ready code. Never leave `todo!()`, `unimplemented!()`, or dummy outputs.
- **SigmaOS Identity Only:** Shipped code, comments, UI strings, and docs must carry SigmaOS identity only — never reference upstream/external project names in shipped code or UI.
- **Verification Gate:** Before marking any change done:
  - Run `bash -n` on every shell script and enforce `set -euo pipefail`.
- **Testing Standard (AAA + FIRST):** Write Fast, Isolated, Repeatable, Self-Validating, Timely tests using Arrange-Act-Assert, including deterministic failure-path tests.
- **Security & Git Hygiene:** Single `main` branch (feature branches only for tested work, merged after tests pass). Never commit secrets/keys/tokens; use env vars or SigmaOS secret manager. Maintain `GPL-3.0-or-later` licensing and SOLID/DRY/KISS/YAGNI principles.
- **Registry Sync:** Keep `COMPONENT.toml` truthful and run `make verify` in `SigmaOS` when changing `[contract]` `provides` or `depends_on`.

### 3.2 Domain-Specific Rules (Storage, Filesystems, Backup & Snapshots)

Architectural and reliability patterns inspired by mature open-source components in this domain:

- **Comparable Open-Source Inspirations:** btrfs-progs & OpenZFS (CoW snapshots, scrub & checksums); restic & BorgBackup (content-defined chunking & deduplication); cryptsetup / LUKS2 (Argon2id key derivation & dm-crypt).

- Never mutate live data in place without write-ahead/CoW staging and `fsync` durability barriers.
- Verify data integrity using cryptographic hashes (BLAKE3/SHA-256) on read-back and restore paths.
- Use memory-safe zeroizing buffers for encryption keys and passphrases; never log key material.
- Include corruption-injection and truncated-write recovery tests in the test suite.

## 4. Future Development Plan (Open-Source Inspired Roadmap)

### 4.1 Immediate Actions (Stabilize & Verify)

- [ ] Add AAA + FIRST unit and failure-path tests so working state advances to `Implemented & Tested`.

### 4.2 Architecture & Feature Roadmap (Storage, Filesystems, Backup & Snapshots)

1. Add CoW snapshot/restore workflows with content-defined chunking and end-to-end integrity scrubbing (btrfs/restic pattern).
2. Integrate Argon2id key derivation and zeroized key-handling for encrypted storage/backup paths.
3. Add automated corruption-injection and truncated-write recovery benchmarks in CI.

<!-- sigmaos-whats-next:begin -->

## What's next

- **Declared maturity:** `Stable`
- **Test evidence:** bash -n clean; stop->shutdown mapping fixed; usage paths verified
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

<!-- sigmaos-whats-next:end -->
