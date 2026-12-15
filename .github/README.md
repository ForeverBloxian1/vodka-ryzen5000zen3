# VODKA 0.7.5 custom build for Ryzen 5000 (Zen 3)

An unofficial build of [VODKA](https://github.com/skuza-oss/vodka) 0.7.5 with
18 community fixes and speedups that VODKA has not released yet. It is not made
or supported by VODKA's developer.

The game core (`vodka.exe`) is compiled for AMD Zen 3 CPUs (Ryzen 5000 series,
for example the Ryzen 5 5600X). It also runs on newer Ryzen CPUs, but may not
start on older Ryzen CPUs or on Intel CPUs.

## Download

Get `vodka-0.7.5-custom-zen3-linux-x86_64.tar.gz` from
[Releases](https://github.com/ForeverBloxian1/vodka-ryzen5000zen3/releases). It is a complete Linux VODKA folder: this core,
VODKA's official 0.7.3 Linux launcher (VODKA has not published a Linux
launcher for 0.7.4 or 0.7.5 yet), the 0.7.5 shader pack and scripts, and the
source. The game files are not included: you need your own.

`SHA256SUMS.txt` in the release lists the files' checksums.

## Installing

If you don't have VODKA on Linux yet:

1. Extract the archive anywhere, for example into `~/Games`.
2. Open `vodka/vodka-launcher` and follow `linux/README.md`: point it at your
   game files, install runtimes with **System → Get Runtimes**, and prepare
   shaders.

If you already have VODKA on Linux:

1. Close the game and the launcher.
2. Back up your own `vodka.exe` and `linux/run.sh`.
3. Copy `vodka.exe` and `linux/run.sh` from the archive over them.

Your saves and settings are kept: they live in `~/.local/share/vodka`, not in
the VODKA folder. To undo, put your backed-up files back, or use the official
`vodka.exe` from [VODKA's releases](https://github.com/skuza-oss/vodka/releases).

The first drives after switching may stutter while pipelines warm up again.
If something breaks, check that it also happens on the official build before
reporting it to VODKA.

## What's included

VODKA v0.7.5 (`926b76cb`) with these open pull requests from
[skuza-oss/vodka](https://github.com/skuza-oss/vodka/pulls) merged:

**Fixes**

| Pull request | Fixes |
|---|---|
| [#1428](https://github.com/skuza-oss/vodka/pull/1428) | Crash when the game's frame context pool runs empty (`+0x8f67e7`) |
| [#2769](https://github.com/skuza-oss/vodka/pull/2769) | GPU "device removed" crashes on NVIDIA under Proton; also sets the NVIDIA shader heap in `linux/run.sh` (NVIDIA cards only) |
| [#2784](https://github.com/skuza-oss/vodka/pull/2784) | Striping on lit surfaces from 0.7.4's lighting split, keeping its speedup |
| [#2777](https://github.com/skuza-oss/vodka/pull/2777) | Streamline's frame-pacing error logged every frame under Proton |
| [#2796](https://github.com/skuza-oss/vodka/pull/2796) | Texture streaming stalls and pop-in on CPUs with up to 16 threads |
| [#2822](https://github.com/skuza-oss/vodka/pull/2822) | Shaders reading stale descriptors across barriers |
| [#2843](https://github.com/skuza-oss/vodka/pull/2843) | Shaders reading stale constants from earlier draws |
| [#2886](https://github.com/skuza-oss/vodka/pull/2886) | Leaking descriptor heap snapshots |
| [#2817](https://github.com/skuza-oss/vodka/pull/2817) | Resources held by idle command lists |
| [#2858](https://github.com/skuza-oss/vodka/pull/2858) | Missed pager release notifications |
| [#2414](https://github.com/skuza-oss/vodka/pull/2414) | Views kept after their textures are released |
| [#2725](https://github.com/skuza-oss/vodka/pull/2725) | Frame generation stuck at 1× after alt-tab or a quick pause |

**Speed**

| Pull request | Change |
|---|---|
| [#2727](https://github.com/skuza-oss/vodka/pull/2727) | CPU tuning for Wine/Proton on 6-core, 12-thread CPUs |
| [#2870](https://github.com/skuza-oss/vodka/pull/2870) | Fewer locks, scans and allocations when recording draws |
| [#2869](https://github.com/skuza-oss/vodka/pull/2869) | Non-temporal memory copies for large uploads |
| [#2867](https://github.com/skuza-oss/vodka/pull/2867) | Lock-free memory-watch fast path |
| [#2882](https://github.com/skuza-oss/vodka/pull/2882) | Faster submit thread, off unless its `VODKA_COPY_BATCH` etc. switches are set |
| [#1633](https://github.com/skuza-oss/vodka/pull/1633) | Even frame pacing |

All credit for these changes goes to their authors, listed on each pull
request.

## Source

This repository holds the complete source of the build: VODKA 0.7.5 with the
pull requests above merged (commit `3c535603c867` of the build branch).
VODKA's CI workflow files are left out; they are not used to build it.
[CUSTOM-BUILD.md](https://github.com/ForeverBloxian1/vodka-ryzen5000zen3/blob/main/CUSTOM-BUILD.md) lists the exact pull request commits and
the build command. The release also has the same source as
`vodka-custom-0.7.5-src.tar.gz`.

VODKA is licensed under GPL-3.0-or-later: see [LICENSE](https://github.com/ForeverBloxian1/vodka-ryzen5000zen3/blob/main/LICENSE).
