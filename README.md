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
  is European. `patches/host-region.patch` adds the option `--console-region pal` to the host, which starts the game as on a
  European console: with `--language es` it's in Spanish, and still runs at 60 Hz. The disc isn't modified.
- `patches/host-pal.patch` adds European video modes and the console's language setting (`--language`) to the host.
- The disc has no Spanish for its memory card messages: the game showed "n/a" in their place. `patches/text-es.txt` has our own
  translation, and `patches/host-text.patch` adds the option `--text-overlay` to the host, which puts those texts in the game's
  string tables as it reads them. The disc isn't modified here either.
- The Android app uses these options when the phone is in Spanish. In any other language the game starts in English.
- `patches/shaders-europe.json` adds to Nimbus's shader list the one this version was seen to use besides.
- Its own Android package name, so it installs beside the original.

The first game, for its European disc, is in [bionicle-gc-recomp-eu](https://github.com/kalasyan/bionicle-gc-recomp-eu).

## Status

**In progress.** On Android (AYN Thor) it runs in Spanish at 60 Hz, with its movies, at the game's own 30 fps. Playing, saving and
loading work. Only the start of the first level was tried so far, and nobody has checked the sound by ear, though there is some.
Linux and Windows are untested.

The health warning at the start is a picture in English. The Spanish memory card messages are new in
0.1.1. On the AYN Thor the ones for saving, loading and autosave show and fit. The error messages (no card, full or damaged card,
formatting) haven't been seen on a device.

## Building

See [`docs/BUILDING.md`](docs/BUILDING.md). Use `--as-released`: the patch is made for the host version in `versions.json`.

## No game data

There is no game code or art in this repository. You need your own copy of the USA disc.

## License

**GPL-3.0-only** (`LICENSE`), the same as the original. Third-party parts are in [`PROVENANCE.md`](PROVENANCE.md), with their
licenses in `LICENSES/`. BIONICLE belongs to its owners.
