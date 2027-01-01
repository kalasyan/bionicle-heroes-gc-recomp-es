<div align="center">

<img src="launcher/icon.png" alt="BIONICLE Heroes icon" width="128">

# BIONICLE Heroes (GameCube, in Spanish)

The native port of *BIONICLE Heroes* by the Nimbus Recomp Project, with the **Spanish texts of the USA disc (`GVHE4F`)** turned on

[![Available on Recompa](https://recompa.app/badge-en.svg)](https://recompa.app/port/bionicle-heroes-recomp/)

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
- The Android app reads the disc you choose through the access Android gives it for that one file. Until 0.1.1 it opened the
  file again by its path, and Android can refuse that ("The file can't be opened.") to an app without access to all files.
- On Qualcomm GPUs the Android app sends the draw settings again after each pipeline change (`launcher/android/vk_state.cpp`),
  as the first game's app does, where an AYN Thor left out parts of the picture. No missing parts were seen in this game.
- The first controller you use is player 1 and the next one player 2 (`patches/host-z-player-order.patch`). Some handhelds always list a virtual
  controller that nobody holds, and it took player 1's place from the console's own buttons. If you change to another controller
  while you play, it is player 2 until you restart the game.
- When the game falls behind, the Android app asks the system for a higher minimum processor speed, and only as much as the game needs
  (`patches/host-z-speed.patch`). Some systems don't allow it, such as the
  AYN Thor's; there the game runs as before.
- Its own Android package name, so it installs beside the original.

The first game, for its European disc, is in [bionicle-gc-recomp-eu](https://github.com/kalasyan/bionicle-gc-recomp-eu).

## Playing on Android

You need Android 11 or newer on a 64-bit ARM device with Vulkan 1.1, and your own USA disc.

1. Download the APK from the [latest release](https://github.com/kalasyan/bionicle-heroes-gc-recomp-es/releases/latest) and install it. You can also [build it](#building).
2. Open it, tap **Choose Disc…** and pick your disc: ISO, GCM, NKit, RVZ, WIA, CISO or GCZ, or a ZIP, 7z or RAR with one inside.
3. Set the phone to Spanish to play in Spanish. In any other language the game starts in English.

## Status

**Playable on Android** (version 0.1.3, tried on an AYN Thor and an AYANEO KONKR Pocket FIT).

| | |
| :--- | :--- |
| Language | Spanish, except the health warning at the start, which is a picture in English |
| Speed | The game's own 30 fps, on a 60 Hz picture |
| Sound, movies, saving and loading | Work |
| Memory card messages | The ones for saving, loading and autosave show and fit. The error messages (no card, full or damaged card, formatting) are translated but haven't been seen on a device |
| Whole game | Not played to the end yet; the detailed checks cover the start of the first level |
| Linux and Windows | Untested |

Known problem: once, the title screen didn't respond to the buttons until the game was reopened. It didn't happen again in ten
more starts, and the cause is unknown.

## Building

See [`docs/BUILDING.md`](docs/BUILDING.md). Use `--as-released`: the patch is made for the host version in `versions.json`.

## No game data

There is no game code or art in this repository. The app in the releases has the game's program translated to native code, but not
the disc or its art, sound or movies: it doesn't work without a disc. You need your own copy of the USA disc.

## License

**GPL-3.0-only** (`LICENSE`), the same as the original. Third-party parts are in [`PROVENANCE.md`](PROVENANCE.md), with their
licenses in `LICENSES/`. BIONICLE belongs to its owners.
