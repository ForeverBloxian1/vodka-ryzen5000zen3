# VODKA 0.7.6b custom build

Unofficial. This source is VODKA v0.7.6 (`157dd277`) with these open pull
requests from https://github.com/skuza-oss/vodka merged in this order:

- Merge skuza-oss/vodka#1428 (pull request head 4e7c0262)
- Merge skuza-oss/vodka#2769 (pull request head 7bb963e1)
- Merge skuza-oss/vodka#2822 (pull request head 04e44f74)
- Merge skuza-oss/vodka#2843 (pull request head 2379fdd0)
- Merge skuza-oss/vodka#2886 (pull request head 61b5ee0d)
- Merge skuza-oss/vodka#2817 (pull request head 4b697583)
- Merge skuza-oss/vodka#2858 (pull request head b7a867a2)
- Merge skuza-oss/vodka#2796 (pull request head 917cf3df)
- Merge skuza-oss/vodka#2777 (pull request head 0ce5c0d5)
- Merge skuza-oss/vodka#2725 (pull request head 434326c7)
- Merge skuza-oss/vodka#2727 (pull request head 362833ec)
- Merge skuza-oss/vodka#2870 (pull request head b9af8a41)
- Merge skuza-oss/vodka#2869 (pull request head 766eac7f)
- Merge skuza-oss/vodka#2867 (pull request head 3aad02ea)
- Merge skuza-oss/vodka#1633 (pull request head 6058f7dd)
- Merge skuza-oss/vodka#1265 (pull request head e68d334f)
- Merge skuza-oss/vodka#3186 (pull request head e3c339c2)
- Merge skuza-oss/vodka#2149 (pull request head 48367109)
- Merge skuza-oss/vodka#2737 (pull request head b5cc5e25)
- Merge skuza-oss/vodka#1742 (pull request head 06c6cf87)
- Merge skuza-oss/vodka#2115 (pull request head 9f3678fa)
- skuza-oss/vodka#2424, ray-tracing part only: the waits around acceleration
  structure copies in `crates/larp-gpu/src/rt.rs` and `barriers.rs`; the rest
  of that pull request is already in 0.7.6
- Merge skuza-oss/vodka#2924 (pull request head c69e54ed)
- Merge skuza-oss/vodka#2803 (pull request head cfa9eb6d)
- Merge skuza-oss/vodka#2844 (pull request head 42641153)
- Merge skuza-oss/vodka#2855 (pull request head 4ba5f273)
- Merge skuza-oss/vodka#2057 (pull request head 65921bd0)
- Merge skuza-oss/vodka#2954 (pull request head afaf7be7)
- Merge skuza-oss/vodka#2892 (pull request head 5dfb5768)
- Merge skuza-oss/vodka#2770 (pull request head d190b2c8)
- Merge skuza-oss/vodka#2764 (pull request head 60dae478)

Resolved by hand against 0.7.6:

- #2796: kept 0.7.6's reader queue entries (with their detile counter) and
  added the pull request's deferred wake-up.
- #2727: kept 0.7.6's translator thread sizing and added the pull request's
  Wine rule (a third of logical CPUs: 4 on 6 cores/12 threads).
- #2870: kept 0.7.6's `draw.rs`, which already has its own bundle key, split
  borrow and standing-table reuse; took the rest of the pull request.
- The later merges clashed only in adjacent code or tests; both sides were
  kept. One test that the #2924 merge left unclosed in `draw.rs` was closed
  in a follow-up commit.

Already part of 0.7.6, so not merged again: #2784 and #2414. Left out: #2882.

Commit: `a2048f01c3d193f0f5e3201e2ec85952c1f60313`

## Build

Cross-compiled on Linux with Rust 1.98.1, cargo-xwin 0.25.0, LLVM 20 and
DXC 1.9, following linux/README.md. Core:

```bash
VODKA_BUILD_ID=<12-hex commit>-<UTC yyyymmddHHMMSS> \
RUSTFLAGS="-C target-cpu=znver3" VODKA_PROFILE=local bash linux/build.sh
```

`target-cpu=znver3` targets Ryzen 5000 (Zen 3); the official release uses
`x86-64-v3`. The output is target/x86_64-pc-windows-msvc/local/vodka.exe.

Linux launcher, from the same commit with the same build ID:

```bash
VODKA_BUILD_ID=<the same ID> bash linux/build-native.sh
```

The release archive was then made with `linux/package.py` (which checks that
the core and launcher carry the same build ID), with the 0.7.6 release's
shader pack and licenses, plus `install.sh` and `README-FIRST.txt`.
Release build ID: `a2048f01c3d1-20261216100305`.
