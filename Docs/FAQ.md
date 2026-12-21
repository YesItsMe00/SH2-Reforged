# Frequently asked questions

## Do I need to own Stronghold 2?

Yes: your own installed copy of [Stronghold 2: Steam Edition](https://store.steampowered.com/app/40960/) (version 1.5). SH2 Reforged holds none of Stronghold 2's art, sound or maps; it reads them from that copy.

## Does it change my Stronghold 2 install?

No. It finds your Steam folder and only reads from it. What it converts goes into its own cache under `%LOCALAPPDATA%\SH2 Reforged`.

## Can I load my old Stronghold 2 saves?

Yes. Open **Load** from the main menu and look under **From Stronghold 2**: it lists the saves in `Documents\Stronghold 2\Saves`. Loading one leaves it as it is; saving writes a save of SH2 Reforged's own, so the import goes one way.

## What can I play in 1.2?

The full Stronghold 2 game: the **War** and **Peace** campaigns, the **Tutorial**, all 19 **Historical Sieges**, the **Conquest Trail**, **Kingmaker**, **Free Build**, custom `.s2m` maps, **Modding** (`Options → Mods`), plus early **Multiplayer** (LAN and Online by invite code) and the **Map Editor**. See [CHANGES.md](CHANGES.md) for everything SH2 Reforged adds and changes.

## Where are saves and settings stored?

In `%LOCALAPPDATA%\SH2 Reforged`, or in the folder you pass with `--user-folder`. The `Cache` folder holds converted assets from your Steam copy (rebuilt automatically on the next start if deleted) as well as custom maps downloaded from multiplayer hosts (re-downloaded if you rejoin).

## Does SH2 Reforged connect to the internet on its own?

Once a day on the main menu it makes a single HTTPS GET request to `https://api.github.com/repos/YesItsMe00/SH2-Reforged/releases/latest` to compare version numbers and show a small notice if a newer build exists. It sends no personal data, account details or telemetry, never downloads or installs files on its own, and continues quietly offline or if the page is unreachable. Online multiplayer connects to Epic Online Services (Relay by default, keeping every player's IP hidden; a host can choose Direct P2P for lower ping, and joining such a room asks you first; no Epic account required) only after you open the Multiplayer screen's Online tab and accept the one-time notice.

## How do I remove SH2 Reforged, and what stays behind?

Use Windows' uninstaller, or delete the game's folder if you used the zip. These stay until you delete them:

- your saves and settings, in `%LOCALAPPDATA%\SH2 Reforged`;
- the game's log, in `%USERPROFILE%\AppData\LocalLow\SH2 Reforged`;
- the last window size, which Windows keeps under `HKEY_CURRENT_USER\Software\SH2 Reforged`;
- crash reports, if the game ever crashed, in `%TEMP%\SH2 Reforged`;
- the reports you made with Ctrl+M, as zip files on your desktop.

Your Stronghold 2 folder was never changed.

## Does SH2 Reforged support mods?

Yes. Open **Options → Mods** to manage folder-based mods under `%LOCALAPPDATA%\SH2 Reforged\Mods`, run **Validate**, or click **Export Reference** for a starter example. Mods can edit or add buildings, units, goods, resource deposits and worker chains, factions, combat effects and abilities, sandboxed Luau scripts, custom UI panels, campaigns, trails, maps, biomes, language packs, sounds, textures, and `.glb` models, and multiplayer lobbies check and sync gameplay mods automatically. See [MODDING.md](MODDING.md) for the full modding guide.

## Why does Windows warn about an unrecognised or unsigned app?

SH2 Reforged is not code-signed. [Getting started](GETTING-STARTED.md#windows-warnings) says why and what to do.

## Windows asks about the firewall in multiplayer

Windows shows a firewall prompt the first time you host a local network game, and may show one the first time you use online play (SH2 Reforged installs per user without asking for administrator rights, so it does not add a firewall rule during install).

- **As the host:** choose **Allow** (for private/home networks) so other computers on your network can join your match. If you clicked **Cancel**, Windows blocks incoming connections to your game — other computers cannot join until you allow `SH2 Reforged.exe` under **Windows Security → Firewall & network protection → Allow an app through firewall**.
- **As a joiner:** join by typing the host's IP address into the **IP Address** bar (the Local Network tab does not list games). Windows normally does not ask a joiner about the firewall; if the host leaves and Windows prompts you during host migration, choose **Allow** so the other players can reconnect to you as the new host.

## How do I change the language?

SH2 Reforged uses the language of your Steam copy of Stronghold 2. Change Stronghold 2's language in Steam (**Properties -> General -> Language**) and start SH2 Reforged again.

## How do I report a bug?

As [Getting started](GETTING-STARTED.md#reporting-a-problem) says: press **Ctrl+M** (or click **Report a Bug** on the **Options → Settings** page), then attach the zip to a [GitHub bug report](https://github.com/YesItsMe00/SH2-Reforged/issues).

## Is SH2 Reforged affiliated with Firefly Studios?

No. Stronghold 2 is a trademark of Firefly Studios. SH2 Reforged is a fan project and isn't affiliated with them.
