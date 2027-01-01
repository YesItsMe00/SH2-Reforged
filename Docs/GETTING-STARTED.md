# Getting started

From a downloaded release to the main menu. Download the latest installer or portable zip from the [Releases](https://github.com/YesItsMe00/SH2-Reforged/releases/latest) page.

## What you need

- 64-bit Windows.
- [Stronghold 2: Steam Edition](https://store.steampowered.com/app/40960/) (version 1.5), installed through Steam. Keep it installed while you play. SH2 Reforged reads its models, textures, sounds, maps and videos, and never changes them.

## Install and launch

1. Install Stronghold 2 in Steam. You don't need to start it.
2. Install or unpack SH2 Reforged:
   - The installer, `SH2-Reforged-<version>-setup.exe`, asks for a folder, adds a Start menu entry and an uninstaller, then finds your Stronghold 2 and prepares the game's cache from it. If that step is skipped or interrupted, the game finishes it on its first start.
   - The zip, `SH2-Reforged-<version>.zip`, unpacks anywhere into a folder `SH2 Reforged`. Run `SH2 Reforged.exe` inside it.
   - Neither file is code-signed: read [Windows warnings](#windows-warnings) before you run them.
3. Start the game. While the cache is not ready, a progress bar comes first; that happens once. At the first start the opening film plays (Esc, Space, Enter or a click skips it). Then the main menu opens.

Your saves, settings and cache live in `%LOCALAPPDATA%\SH2 Reforged`.

## Windows warnings

SH2 Reforged is published anonymously, and a Windows code-signing certificate needs a verified real name or a registered company with public directors, so the installer and `SH2 Reforged.exe` are not code-signed. Every new release starts with no reputation at Microsoft.

- **Windows Defender SmartScreen ("Windows protected your PC"):** click **More info**, then **Run anyway**.
- **Windows 11 Smart App Control:** when it is **On**, Windows may block an unsigned program it does not yet trust, and then offers no way to allow it. We never ask you to turn it off: whether you change Windows' security settings is your own choice.
- **Want to check the file first?** See the [VirusTotal scan of the 1.3.0 installer](https://www.virustotal.com/gui/file/8d442363c63ff8466e75d8479209b1a789fa7a661def0b394fc45e3007bf9719). One of 54 scanners, Arctic Wolf, calls it "Unsafe". It names no virus: it scores files by itself, and new unsigned programs often score badly. All the others find nothing.
- **Checking the file:** every release page lists the SHA-256 checksum of the installer and of the zip. In PowerShell, `Get-FileHash` gives the checksum of your download, to compare with the release page's line:

  ```powershell
  Get-FileHash .\SH2-Reforged-1.3.0-setup.exe -Algorithm SHA256
  ```

## Updating

Run a newer release's installer over your install, or unpack a newer zip. Your saves and settings in `%LOCALAPPDATA%\SH2 Reforged` stay.

## Uninstalling

Use Windows' uninstaller, or delete the game's folder if you used the zip. The uninstaller asks whether to remove the cache; your saves and settings stay either way.

## If the game will not start

The game carries the runtime it needs, so a clean Windows is enough. If it does not start, or says "Failed to initialize", it is almost always an antivirus that removed one of the game's files, or a download that did not finish or was altered: download it again from our GitHub release page, check it against its `SH2-Reforged-<version>-SHA256.txt`, and restore and allow anything your antivirus quarantined inside the game folder or its `SH2 Reforged_Data` folder. A copy from anywhere other than our GitHub downloads may have missing or altered files.

## Reporting a problem

Press **Ctrl+M** in the main menu or during a match, or click **Report a Bug** on the **Options → Settings** page. A zip lands on your Desktop (or your reports folder if the Desktop cannot be written) with your note, your computer's details, the game's logs and settings, and this session's marks with their pictures, saves and replays. Your Windows user name and computer name are taken out, and nothing is sent anywhere. Attach the zip to a bug report on [GitHub Issues](https://github.com/YesItsMe00/SH2-Reforged/issues).

Questions and answers: [FAQ](FAQ.md).
