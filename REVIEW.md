<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/nbd-vram

## What matters

- RESMP-DEV/nbd-vram is the source of truth for the P100 HBM2 memory shelf fork: the upstream nbd-vram daemon, which serves GPU VRAM as swap space on Linux over the NBD protocol, kept as the Stage 2 baseline, plus staged work for a programmable HBM2 spill tier.
- The upstream baseline stays unchanged: `nbd-vram.c`, the `Makefile` baseline rule, `systemd/`, `udev/`, and `benchmarks/`.
- `test/unit/` runs on macOS and is the green CI signal; `test/integration/` is host-only on Linux with a P100.
- The daemon keeps two swap-deadlock safeguards, `mlockall(MCL_CURRENT | MCL_FUTURE)` and `prctl(PR_SET_IO_FLUSHER)`, plus `OOMScoreAdjust=-1000`.
- `VRAM_NBD_THREADS` and `VRAM_NBD_CONNECTIONS` are set to `nproc` at install and should match each other.

## Blocking

- A change that edits the Stage 2 baseline files (`nbd-vram.c`, the `Makefile` baseline rule, `systemd/`, `udev/`, `benchmarks/`) instead of adding a staged path under `kernel/`, `gdr/`, or `sidecar/`.
- A change that removes `mlockall(MCL_CURRENT | MCL_FUTURE)` or `prctl(PR_SET_IO_FLUSHER)` from the daemon.
- A change that lets `VRAM_NBD_THREADS` and `VRAM_NBD_CONNECTIONS` diverge.
- A change that builds the kernel module or real `kernels.o` on macOS, where only stub kernels build.

## Accepted

- Do not flag the stub kernels built by `make all` on macOS: `README.md` says real CUDA kernels build only on the Linux and P100 host.

## Severity calibration

- **critical:** Credible data loss or corruption, credential exposure, unsafe hardware access, or a swap deadlock that freezes the machine.
- **high:** A reproducible correctness, compatibility, or security defect with a reachable changed-code path.
- **medium:** A real gap that does not break the contract: a missing test or a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- `make test` passes on the change, with its exit code in the PR body.
- `make all` builds the gdr library and sidecar on macOS, with its exit code in the PR body.
- A host-only change to the kernel module or real CUDA kernels records its Linux and P100 run in `docs/VALIDATION.md`.
