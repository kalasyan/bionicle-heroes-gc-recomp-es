<div align="center">

<img src="launcher/icon.png" alt="BIONICLE Heroes icon" width="128">

# BIONICLE Heroes (GameCube, in Spanish)

The native port of *BIONICLE Heroes* by the Nimbus Recomp Project, with the **Spanish texts of the USA disc (`GVHE4F`)** turned on

</div>

## Based on Nimbus's port

This is a modified version of **[Bionicle-heros-recomp](https://github.com/thebabyhippo303/Bionicle-heros-recomp)** by
**[thebabyhippo303 and the Nimbus Recomp Project](https://nimbusrecomp.org)**. They made the port, its launchers and every tool it stands on:

- [Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter), which translates the game's PowerPC code to C
- [Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden), the GameCube host
- [Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence), the Vulkan renderer

The build script and the Android app come from their [Bionicle-GC-Recomp](https://github.com/thebabyhippo303/Bionicle-GC-Recomp).

This one uses the same USA disc (`GVHE4F`, revision 1). If you play in English, use theirs. This one isn't made or endorsed
by them, so please report its problems here and not to them.

## What this version changes (since 2026-12-30)

- The disc holds the game's texts in Spanish, but the USA version only asks the console for its language when the console
  is European. This version is meant to answer that question and start in Spanish. The disc isn't modified.
- `patches/host-pal.patch` adds European video modes and the console's language setting (`--language es`) to the host.
- The Android app passes the phone's language to the game.
- Its own Android package name, so it installs beside the original.

The first game, for its European disc, is in [bionicle-gc-recomp-eu](https://github.com/kalasyan/bionicle-gc-recomp-eu).

## Status

**In progress.** The game starts on Android (AYN Thor) at 60 Hz. The change that turns on Spanish isn't in this repository yet:
it is still being tested.

## Building

See [`docs/BUILDING.md`](docs/BUILDING.md). Use `--as-released`: the patch is made for the host version in `versions.json`.

## No game data

There is no game code or art in this repository. You need your own copy of the USA disc.

## License

**GPL-3.0-only** (`LICENSE`), the same as the original. Third-party parts are in [`PROVENANCE.md`](PROVENANCE.md), with their
licenses in `LICENSES/`. BIONICLE belongs to its owners.
