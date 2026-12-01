# NOTICE

## Game ownership and non-affiliation

*Unity of Command II* is developed by **Chancellors Foundry** and published by
**Matrix Games**. All game content — including the original versions of the
files this mod replaces or adds inside the game's installation directory —
remains the property of its respective copyright holders.

This project is a **fan-made modification**. It is not affiliated with,
endorsed by, sponsored by, or supported by Chancellors Foundry or Matrix
Games. All trademarks are the property of their respective owners.

Please support the original game.

## What this repository does and does not contain

This repository contains **only** release packages and documentation written
for this project. It does **not** contain the original game files.

The release packages contain:

* files **added** by this mod (its own helper modules and its own localisation
  and UI resource fragments), and
* files **modified** by this mod, which are derived from the game files that
  the player already has installed.

**From 2.0.0 on, a release package also carries copies of the original game
files it replaces** — the originals of the files the installer overwrites,
inside the package's `restore/` and `vanilla/` folders. The installer needs
them to put the game back without Steam's *Verify integrity of game files*,
which would also overwrite the files of other mods. Those copies are the
property of their respective copyright holders, exactly like the files they
were taken from; they are included for the player's own installation only.
To use the mod you must own the game; the mod is applied to your own
installation.

## Third-party components

* **PyYAML** — used by the project's build and verification tooling.
  Copyright (c) 2017-2021 Ingy dot net and the PyYAML contributors.
  Licensed under the MIT License.

## Mod's own work

The mod's own source files, option strings, native tooltip bindings and the
documentation in this repository are released under the MIT License; see
[LICENSE](LICENSE).

## Installation footprint

Installing this mod **replaces seven original game files and adds eleven new
files**, in two places: the game installation directory (`lib`, `_packages`)
and the user package folder `%LOCALAPPDATA%\.uoc2\_packages\actual_outcome\`.
The installer keeps a backup of what it replaces and restores it on request.

Both operations are fully reversible: `回退.bat` / Undo puts the game back
into the state it was in before the installation, and `清理.bat` / Cleanup
uninstalls the mod and restores the original files from the copies inside the
package. The full list is documented in the installation guide shipped with
every release.

