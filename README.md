# SH2 Reforged

SH2 Reforged is a ground up rebuild of Stronghold 2 (2005) in C# and Unity. It gives the classic medieval castle simulator a modern engine built to last.

To play, you need **64-bit Windows** and **[Stronghold 2: Steam Edition](https://store.steampowered.com/app/40960/) (version 1.5)** installed through Steam. SH2 Reforged reads Stronghold 2's files directly without changing them; this repository and its releases include none of Firefly's game files.

## Download and install

Grab the latest release from **[Releases](https://github.com/YesItsMe00/SH2-Reforged/releases/latest)**:

- **`SH2-Reforged-1.2.0-setup.exe`** — Windows installer (recommended): installs the game, adds a Start menu shortcut and uninstaller, and prepares the first-start cache.
- **`SH2-Reforged-1.2.0.zip`** — portable archive: unpack anywhere and run `SH2 Reforged.exe`.
- **`SH2-Reforged-1.2.0-SHA256.txt`** — SHA-256 checksums for verifying your download.

Because SH2 Reforged is published anonymously and is not code-signed, Windows SmartScreen will show an unrecognised-app warning on first run. Read **[Getting started — Windows warnings](Docs/GETTING-STARTED.md#windows-warnings)** before running the installer or game.

## What is different from classic Stronghold 2

- **Modern engine:** Frame-rate-independent simulation at any resolution and refresh rate, multi-core pathfinding, and all 8 Steam Edition languages.
- **The full classic game:** Both campaigns, Tutorial, all 19 Historical Sieges, Conquest Trail, Kingmaker, Free Build, custom maps, and old Stronghold 2 saves.
- **More in Kingmaker:** Up to 32 lords and 8 teams on maps up to 1,024×1,024 tiles, optional rules, Spectator mode, Rewind, and automatic saves.
- **Multiplayer & Map Editor *(early)*:** LAN and online play by invite code (no Epic account required) with computer lords, plus a built-in Map Editor.
- **Modding:** Folder-based mods (`Options → Mods`) with custom buildings, units, goods, deposits and worker chains, factions, combat effects and abilities, sandboxed Luau scripting, custom UI panels, bundled campaigns/maps/biomes/`.glb` models, and multiplayer mod sync.

Full list of changes: **[Docs/CHANGES.md](Docs/CHANGES.md)**.

## Help and bug reports

- **Install guide & troubleshooting:** [Docs/GETTING-STARTED.md](Docs/GETTING-STARTED.md)
- **Modding guide:** [Docs/MODDING.md](Docs/MODDING.md)
- **Common questions:** [Docs/FAQ.md](Docs/FAQ.md)
- **Report a bug:** Press **Ctrl+M** in the main menu or during a match (or click **Report a Bug** on the **Options → Settings** page) to save a private diagnostic zip on your Desktop (or your reports folder if the Desktop cannot be written; Windows user name and computer name stripped automatically; nothing is uploaded on its own), then attach it to a report on **[Issues](https://github.com/YesItsMe00/SH2-Reforged/issues)**.

## People

SH2 Reforged is created and directed by [@YesItsMe00](https://github.com/YesItsMe00).

Contributors:
- **Kyr0sus ([@Gyrosaze](https://github.com/Gyrosaze))** — the computer lords' tunnel planner (*Lords Dig Tunnels*, his code fitted to SH2 Reforged), the ideas behind several match options, the gatehouse's repair button and map editor tools (placement preview, ruined towers and keeps, equipment and moat brushes, map resizing, extra invasion sides), several bug pointers, and more to come.
- **[@crycodebaby](https://github.com/crycodebaby)** — the simulation's scripting hook (built in for future mod support).

## Affiliation, source and licence

This repository hosts the game's releases, documentation and issue tracker; source code is not published.

Stronghold 2 is a trademark of Firefly Studios. SH2 Reforged is an unofficial fan project and is not affiliated with or endorsed by Firefly Studios.

Copyright © 2026 the SH2 Reforged authors. See [LICENSE](LICENSE) for SH2 Reforged's terms and [Docs/THIRD-PARTY.md](Docs/THIRD-PARTY.md) for third-party licences.
