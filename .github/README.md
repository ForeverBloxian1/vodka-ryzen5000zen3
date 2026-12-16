# VODKA 0.7.6b custom build for Ryzen 5000 (Zen 3)

An unofficial build of [VODKA](https://github.com/skuza-oss/vodka) 0.7.6 with
31 community fixes and speedups that VODKA has not released yet. It is not made
or supported by VODKA's developer.

The game core (`vodka.exe`) is compiled for AMD Zen 3 CPUs (Ryzen 5000 series,
for example the Ryzen 5 5600X). It also runs on newer Ryzen CPUs, but may not
start on older Ryzen CPUs or on Intel CPUs. `install.sh` checks this for you.

## Download

Get `vodka-0.7.6b-custom-zen3-linux-x86_64.tar.gz` from
[Releases](https://github.com/ForeverBloxian1/vodka-ryzen5000zen3/releases). It is a complete Linux VODKA folder: this core,
VODKA's Linux launcher built from the same source, the 0.7.6 shader pack and
scripts, a setup script and the source. The game files are not included: you
need your own.

`SHA256SUMS.txt` in the release lists the files' checksums.

## Installing

1. Extract the archive into `~/Games`. You get `~/Games/vodka`.
2. Copy your game files into `~/Games/vodka/game`, so that
   `~/Games/vodka/game/game_scarlett_master.exe` exists.
3. In a terminal, run once:

   ```bash
   bash ~/Games/vodka/install.sh
   ```

   It adds the `vodka` command, points the launcher at that game folder
   (asking first if you have settings from another VODKA folder), checks your
   CPU and system, and offers to download Microsoft's shader compiler.

After that, type `vodka` in a terminal to open the launcher (`vodka --play`
starts the game directly). On the first start, get the runtimes the launcher
asks for and prepare shaders. `README-FIRST.txt` in the archive has the
details and suggested settings for RTX 30-series cards with 8 GB.

Needs umu-launcher, Proton (GE-Proton or Proton Experimental), curl,
cabextract, GTK 3 and WebKitGTK 4.1. Bazzite has all of them.

Your saves and settings are kept: they live in `~/.local/share/vodka` and
`~/.config/vodka`, not in the VODKA folder. The first drives after switching
may stutter while pipelines warm up again. If something breaks, check that it
also happens on the official build before reporting it to VODKA.

**Known issue:** in testing, the game once closed with a GPU "device removed"
error right after a grenade exploded. It has not been reproduced yet. If it
happens to you, turn on **Settings → Advanced → GPU crash details** and keep
`~/.cache/vodka/last-run.log` before starting the game again.

## What's included

VODKA v0.7.6 (`157dd277`) with these open pull requests from
[skuza-oss/vodka](https://github.com/skuza-oss/vodka/pulls) merged:

**Fixes**

| Pull request | Fixes |
|---|---|
| [#3186](https://github.com/skuza-oss/vodka/pull/3186) | Black squares in the sky since 0.7.4 |
| [#1428](https://github.com/skuza-oss/vodka/pull/1428) | Crash when the game's frame context pool runs empty (`+0x8f67e7`) |
| [#2769](https://github.com/skuza-oss/vodka/pull/2769) | GPU "device removed" crashes on NVIDIA under Proton; also sets the NVIDIA shader heap in `linux/run.sh` |
| [#2424](https://github.com/skuza-oss/vodka/pull/2424) | Waits around ray-tracing structure copies, for NVIDIA GPU faults under Wine (ray-tracing part only) |
| [#2796](https://github.com/skuza-oss/vodka/pull/2796) | Texture streaming stalls and pop-in on CPUs with up to 16 threads |
| [#2822](https://github.com/skuza-oss/vodka/pull/2822) | Shaders reading stale descriptors across barriers |
| [#2843](https://github.com/skuza-oss/vodka/pull/2843) | Shaders reading stale constants from earlier draws |
| [#2886](https://github.com/skuza-oss/vodka/pull/2886) | Leaking descriptor heap snapshots |
| [#2817](https://github.com/skuza-oss/vodka/pull/2817) | Resources held by idle command lists |
| [#2858](https://github.com/skuza-oss/vodka/pull/2858) | Missed pager release notifications |
| [#2855](https://github.com/skuza-oss/vodka/pull/2855) | Descriptor slots of exited threads never reclaimed |
| [#2892](https://github.com/skuza-oss/vodka/pull/2892) | Stale ray-tracing tables kept between builds |
| [#2725](https://github.com/skuza-oss/vodka/pull/2725) | Frame generation stuck at 1× after alt-tab or a quick pause |
| [#2777](https://github.com/skuza-oss/vodka/pull/2777) | Streamline's frame-pacing error logged every frame under Proton |
| [#1265](https://github.com/skuza-oss/vodka/pull/1265) | Memory sharing for the alias pool on 12 GB cards |

**Speed**

| Pull request | Change |
|---|---|
| [#2924](https://github.com/skuza-oss/vodka/pull/2924) | Fewer per-draw CPU costs |
| [#2727](https://github.com/skuza-oss/vodka/pull/2727) | CPU tuning for Wine/Proton on 6-core, 12-thread CPUs |
| [#2870](https://github.com/skuza-oss/vodka/pull/2870) | Fewer locks, scans and allocations when recording draws |
| [#2869](https://github.com/skuza-oss/vodka/pull/2869) | Non-temporal memory copies for large uploads |
| [#2867](https://github.com/skuza-oss/vodka/pull/2867) | Lock-free memory-watch fast path |
| [#1633](https://github.com/skuza-oss/vodka/pull/1633) | Even frame pacing |
| [#2149](https://github.com/skuza-oss/vodka/pull/2149), [#2115](https://github.com/skuza-oss/vodka/pull/2115), [#1742](https://github.com/skuza-oss/vodka/pull/1742), [#2737](https://github.com/skuza-oss/vodka/pull/2737), [#2803](https://github.com/skuza-oss/vodka/pull/2803), [#2844](https://github.com/skuza-oss/vodka/pull/2844), [#2057](https://github.com/skuza-oss/vodka/pull/2057), [#2954](https://github.com/skuza-oss/vodka/pull/2954), [#2770](https://github.com/skuza-oss/vodka/pull/2770), [#2764](https://github.com/skuza-oss/vodka/pull/2764) | Smaller CPU savings: faster key hashing, upload-block lookups, pipeline flags computed once, and bookkeeping |

All credit for these changes goes to their authors, listed on each pull
request.

## Source

This repository holds the complete source of the build: VODKA 0.7.6 with the
pull requests above merged (commit `a2048f01c3d1` of the build branch).
VODKA's CI workflow files are left out; they are not used to build it.
[CUSTOM-BUILD.md](https://github.com/ForeverBloxian1/vodka-ryzen5000zen3/blob/main/CUSTOM-BUILD.md) lists the exact pull request commits and
the build commands. The release also has the same source as
`vodka-custom-0.7.6b-src.tar.gz`. The 0.7.5 build is still under
[Releases](https://github.com/ForeverBloxian1/vodka-ryzen5000zen3/releases).

VODKA is licensed under GPL-3.0-or-later: see [LICENSE](https://github.com/ForeverBloxian1/vodka-ryzen5000zen3/blob/main/LICENSE).
