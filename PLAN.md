# PLAN

Completed work is preserved in [the log](docs/PLAN_LOG.md). Earlier design ideas are [deferred context](docs/plan_context/legacy-roadmap.md), not commitments for this polish pass.

## Library polish

- [x] Reduce Rust key allocation and duplicate decoding without changing ordering or the ABI; 5,102,985 parity cases, 2,834 checks, and seven CI targets pass (done 2026-11-17 14:37 EST; commit 61fc1cf).
- [x] Ship the POSIX `romantic-collate` alias as a relative symlink to `collate` and keep the existing command (done 2026-11-17 14:15 EST; commit 3ff5864).
- [x] Sort Elixir batches in the Rust-backed native adapter, preserving the original order of ties and returning the original binaries (done 2026-11-17 13:54 EST; commit 8331f1f).
- [x] Verify pushed exact-commit CI and the README badge for Unicode structural ordering and stable sorting; Answer: origin/yolo equals 0470ebb, all seven Mechatron targets passed, and the endpoint and rendered README badge report PASSING; 2811 checks, parity, and four foreign Zig builds pass (done 2026-11-17 09:46 EST; commit 0470ebb).
