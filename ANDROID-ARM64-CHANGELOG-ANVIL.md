# Anvil Android ARM64 port changelog

Source version: Anvil 3.15.5  
Target: Android Bionic, `aarch64-linux-android`, API 24, NDK r27c (27.2.12479018)

## Changes

- Added AArch64 NEON feature-transformer row updates for both full accumulator refreshes and incremental add/subtract updates in `src/eval/nnue.rs`.
- Added baseline NEON pairwise CReLU and signed-int8 first-layer kernels for the current dense NNUE network.
- Added an AArch64 NEON FMA implementation for the L1/L2/L3 floating-point tail.
- Added a separately compiled ARM DotProd (`SDOT`) first-layer implementation, gated by Rust's `target_feature = "dotprod"`.
- Corrected the repeated 4-byte activation vector to reinterpret the duplicated `u32` vector directly as signed 8-bit lanes in both NEON kernels.
- Kept the baseline ARM64 artifact free of SDOT/UDOT. Devices without DotProd must use the baseline artifact.
- Added `.github/workflows/android.yml` to build and upload both Android variants.
- Documented the artifacts and CPU compatibility in `README.md`.

## Network

The uploaded repository already contains `src/eval/net.nnue`; the Android workflow uses it directly
through the existing `include_bytes!` and does not fetch or substitute another network.

- File size: 6,444,136 bytes
- SHA-256: `6f39b97d2e751396def065ef413d463eff75bf88ca2b356a22deaa7b5e896c96`
- Header: `N_HIDDEN=1024`, `QA=255`, `QB=0`, `N_BUCKETS=8`, `OUT_SCALE=400`, activation `2`,
  four input king buckets, mirrored layout
- Dense dimensions: `L1=16`, `L2=32`

## Preserved behavior

- Search, move generation, NNUE weights, score scaling, and UCI protocol are not intentionally changed.
- Anvil remains single-threaded, as in the source version.
- The source's 32 MiB search-thread stack setting is retained; no unverified stack reduction was made.
- Android uses the Rust standard allocator path. The Linux transparent-huge-page allocator is gated on
  `target_os = "linux"` and therefore is not enabled for Android.

## Verification status

The source and network structure were inspected, the network header was decoded, and the target-specific
code paths and CI checks were added. This working environment does not contain `rustc` or `cargo`, and
network access to install a Rust toolchain is unavailable. Therefore the Rust unit tests and actual
Android cross-build have **not** been executed locally. The workflow compiles the Android test harness
with `--no-run`, builds both engine binaries, checks AArch64 PIE and `/system/bin/linker64`, verifies
16 KiB PT_LOAD alignment, checks for NEON instructions, and requires SDOT only in the DotProd artifact.
Native AArch64 execution of the new NEON equivalence tests remains a device-side validation step.
