# VODKA 0.7.5 custom build

Unofficial. This source is VODKA v0.7.5 (`926b76cb`) with these open pull
requests from https://github.com/skuza-oss/vodka merged in this order:

- Merge skuza-oss/vodka#1428 (pull request head 4e7c0262)
- Merge skuza-oss/vodka#2769 (pull request head 7bb963e1)
- Merge skuza-oss/vodka#2784 (pull request head 05de61de)
- Merge skuza-oss/vodka#2822 (pull request head 04e44f74)
- Merge skuza-oss/vodka#2843 (pull request head 954c0a1e)
- Merge skuza-oss/vodka#2886 (pull request head 61b5ee0d)
- Merge skuza-oss/vodka#2817 (pull request head 8f3c7324)
- Merge skuza-oss/vodka#2858 (pull request head ca2f0461)
- Merge skuza-oss/vodka#2796 (pull request head 917cf3df)
- Merge skuza-oss/vodka#2777 (pull request head 0ce5c0d5)
- Merge skuza-oss/vodka#2725 (pull request head 434326c7)
- Merge skuza-oss/vodka#2414 (pull request head 42aad1fe)
- Merge skuza-oss/vodka#2727 (pull request head 6b10acbc)
- Merge skuza-oss/vodka#2870 (pull request head b9af8a41)
- Merge skuza-oss/vodka#2869 (pull request head 766eac7f)
- Merge skuza-oss/vodka#2867 (pull request head 3aad02ea)
- Merge skuza-oss/vodka#2882 (pull request head a4d6b44b)
- Merge skuza-oss/vodka#1633 (pull request head 6058f7dd)

Three merges overlapped with an earlier one in a single spot each; both sides
were kept: a test assertion in `crates/larp-gpu/src/texevents.rs` (#2796),
the runtime-only setting list in `crates/larp-gpu/src/pipeline/manifest.rs`
(#2727) and two new tests in `crates/larp-gpu/src/draw.rs` (#2870).

Commit: `3c535603c867aa019419afa040cdeceeb635ed52`

## Build

Cross-compiled on Linux with Rust 1.98.1, cargo-xwin 0.25.0, LLVM 20 and
DXC v1.8.2505.1, following linux/README.md:

```bash
VODKA_BUILD_ID=<12-hex commit>-<UTC yyyymmddHHMMSS> \
RUSTFLAGS="-C target-cpu=znver3" VODKA_PROFILE=local bash linux/build.sh
```

`target-cpu=znver3` targets Ryzen 5000 (Zen 3); the official release uses
`x86-64-v3`. The output is target/x86_64-pc-windows-msvc/local/vodka.exe.
