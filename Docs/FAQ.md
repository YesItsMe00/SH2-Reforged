# Frequently asked questions

## Do I need to own Stronghold 2?

Yes: your own installed copy of [Stronghold 2: Steam Edition](https://store.steampowered.com/app/40960/) (version 1.5). SH2 Reforged holds none of Stronghold 2's art, sound or maps; it reads them from that copy.

## What PC do I need?

Windows 10 or 11 (64-bit) and your own installed copy of Stronghold 2: Steam Edition (1.5). Integrated graphics run on the Low preset; a dedicated graphics card is recommended for Medium or High with seasons and weather on. **16 GB of memory is recommended for 32 lords on the largest (1,024-tile) maps.** The game carries the runtime it needs, so there is nothing else to install.

## Does it change my Stronghold 2 install?

No. It finds your Steam folder and only reads from it. What it converts goes into its own cache under `%LOCALAPPDATA%\SH2 Reforged`.

## Can I load my old Stronghold 2 saves?

Yes. Open **Load** from the main menu and look under **From Stronghold 2**: it lists the saves in `Documents\Stronghold 2\Saves`. Loading one leaves it as it is; saving writes a save of SH2 Reforged's own, so the import goes one way.

## What can I play in 1.3?

The full Stronghold 2 game: the **War** and **Peace** campaigns, the **Tutorial**, all 19 **Historical Sieges**, the **Conquest Trail**, **Kingmaker**, **Free Build**, custom `.s2m` and Steam Workshop maps, **Living World** seasons, weather, day and night, and **Photo Mode** (`F11`), **Modding** (`Options → Mods`), plus early **Multiplayer** (online: join an open game or use an invite code) and the **Map Editor**. See [CHANGES.md](CHANGES.md) for everything SH2 Reforged adds and changes.

## Where are saves and settings stored?

In `%LOCALAPPDATA%\SH2 Reforged`, or in the folder you pass with `--user-folder`. The `Cache` folder holds converted assets from your Steam copy (rebuilt automatically on the next start if deleted) as well as custom maps downloaded from multiplayer hosts (re-downloaded if you rejoin). It also keeps copies of the Workshop maps you played, which a save may need if the map is later changed or removed.

## Does SH2 Reforged connect to the internet on its own?

Once a day on the main menu it makes a single HTTPS GET request to `https://api.github.com/repos/YesItsMe00/SH2-Reforged/releases/latest` to compare version numbers and show a small notice if a newer build exists. It sends no personal data, account details or telemetry, never downloads or installs files on its own, and continues quietly offline or if the page is unreachable. Online multiplayer requires version 1.3.0 or newer and connects to Epic Online Services (Relay by default, keeping every player's IP hidden; a host can choose Direct P2P for lower ping, and joining such a room asks you first; no Epic account required) only after you open the Multiplayer screen and accept the one-time notice.

## How do I remove SH2 Reforged, and what stays behind?

Use Windows' uninstaller, or delete the game's folder if you used the zip. These stay until you delete them:

- your saves and settings, in `%LOCALAPPDATA%\SH2 Reforged`;
- the game's log, in `%USERPROFILE%\AppData\LocalLow\SH2 Reforged`;
- the last window size, which Windows keeps under `HKEY_CURRENT_USER\Software\SH2 Reforged`;
- crash reports, if the game ever crashed, in `%TEMP%\SH2 Reforged`;
- the reports you made with Ctrl+M, as zip files on your desktop.

Your Stronghold 2 folder was never changed.

## Does SH2 Reforged support mods?

Yes. To install one, open **Options → Mods**, click **Open Folder**, copy the mod's folder into it, click **Reload** and switch it on.

Mod makers: open **Options → Mods** to manage folder-based mods under `%LOCALAPPDATA%\SH2 Reforged\Mods`, and open **Mod Makers...** there to run **Validate Mods** or **Export Reference** for a starter example. Mods can edit or add buildings, units, siege engines, goods, resource deposits and worker chains, economy rules, factions (with walls of their own), custom AI lords, unit voices, combat effects and abilities, sandboxed Luau scripts, custom UI panels, maps, biomes, language packs (including right-to-left scripts), sounds, textures, and `.glb` models with custom-skeleton animations, and multiplayer lobbies check gameplay mods and can send those whose authors allow it. Campaigns and trails are not supported by mods. See [MODDING.md](MODDING.md) for the full modding guide.

## Why does Windows warn about an unrecognised or unsigned app?

SH2 Reforged is not code-signed. [Getting started](GETTING-STARTED.md#windows-warnings) says why and what to do.

## The game will not start, or says “Failed to initialize”

Almost always this is an antivirus that removed one of the game's files, or a download that did not finish or was changed. Download the game from our GitHub release page, check it against its `SH2-Reforged-<version>-SHA256.txt`, and if your antivirus quarantined anything inside the game folder or `SH2 Reforged_Data`, restore it and allow the game. A copy taken from anywhere other than our GitHub downloads may have missing or altered files; we can only help with our GitHub release.

## Can I play over a local network?

No. Support for local network play has been removed indefinitely, and multiplayer is now online only. Friends in the same house can still play together with an invite code, and no Epic account is needed.

## Windows asks about the firewall in multiplayer

Windows may show a firewall prompt the first time you host or join an online match (SH2 Reforged installs per user without asking for administrator rights, so it does not add a firewall rule during install).

Choose **Allow** (for private or home networks) so other players can reach you. If you clicked **Cancel**, you can let the game through later in Windows Security (`Firewall & network protection → Allow an app through firewall`) and allow `SH2 Reforged.exe`. Relay play (the default, which keeps your IP hidden) usually needs no prompt; Direct P2P and host migration may ask.

## How do I change the language?

Open **Options → Settings → Game → Language** to pick any language installed with Stronghold 2 or any enabled drop-in language pack (including right-to-left scripts). By default SH2 Reforged starts in the language of your Steam copy of Stronghold 2, which you can also change in Steam (**Properties → General → Language**). Stronghold 2's own text appears in your chosen Steam language; SH2 Reforged's added text is in English and can be translated by community language packs.

## How do I report a bug?

As [Getting started](GETTING-STARTED.md#reporting-a-problem) says: press **Ctrl+M** (or click **Report a Bug** on the **Options → Settings** page), then attach the zip to a [GitHub bug report](https://github.com/YesItsMe00/SH2-Reforged/issues).

## Is SH2 Reforged affiliated with Firefly Studios?

No. Stronghold 2 is a trademark of Firefly Studios. SH2 Reforged is a fan project and isn't affiliated with them.
