<h1 align="center">Perimeter</h1>

<p align="center">
  <b>A tidy Windows desktop, without moving a single file.</b><br>
  Translucent zones on your desktop that group your icons, live folder windows, sorting rules and one-click hiding.
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/aphlox/perimeter-releases?label=download&sort=semver"></a>
  <img alt="Windows 10 1903+ / 11" src="https://img.shields.io/badge/Windows-10%201903%2B%20%7C%2011-0078D4">
  <img alt="x64 and ARM64" src="https://img.shields.io/badge/arch-x64%20%7C%20ARM64-555">
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download the latest version</b></a> ·
  <a href="CHANGELOG.md">What's new</a> ·
  <a href="README.tr.md">Türkçe</a>
</p>

<p align="center">
  <img src="docs/screenshots/zone-programs.png" alt="A Perimeter zone on the desktop grouping program shortcuts" width="438">
  <img src="docs/screenshots/zone-games.png" alt="A smaller zone grouping game shortcuts" width="441">
</p>

---

> **This repository contains release files only** — the MSI installers, their checksums and `latest.json`, the
> manifest Perimeter reads to tell you a new version is out. The source code is kept private for now.

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Requirements](#requirements)
- [Download and install](#download-and-install)
- [First steps](#first-steps)
- [Updating](#updating)
- [Uninstalling](#uninstalling)
- [Privacy](#privacy)
- [Your files are safe](#your-files-are-safe)
- [Troubleshooting](#troubleshooting)
- [Reporting a problem](#reporting-a-problem)

## Features

- **Zones on the desktop** — translucent, resizable areas that live on the desktop layer, behind all windows.
  Drag icons in; move, resize, rename, roll up to the title bar, add tabs, pick colours and opacity.
- **Folder Windows** — show any folder (local, OneDrive, network) live on the desktop, with icon, list and details
  views and a filter such as `*.pdf;*.zip`.
- **Sorting rules** — new desktop items go to the right zone automatically (by extension, name, shortcut target,
  dates or size). *Organize by type* sets up sensible zones in one step.
- **Quick-hide** — double-click an empty spot on the desktop to hide every zone and icon; double-click again to bring
  them back.
- **Overlay** — press **Ctrl+Alt+Space** to bring your zones above all windows, then go straight back.
- **Snapshots, export and import** — automatic layout snapshots, and layouts you can move to another PC.
- **Survives real life** — Explorer restarts, reboots, sleep, and monitor or resolution changes.
- **English and Turkish**, switchable without a restart.
- **Light on resources** — about 0 % CPU when idle and under 100 MB of memory with ten zones.

## Screenshots

The zones at the top of this page are real Perimeter zones on a Windows 11 desktop. Below is the Settings window
(shown in Turkish; Perimeter switches between English and Turkish without a restart).

<p align="center">
  <img src="docs/screenshots/settings-general.png" alt="Perimeter Settings, General page: language, start at sign-in, desktop right-click menu" width="640">
</p>

## Requirements

| | |
|---|---|
| Windows | Windows 10 version 1903 or later, or Windows 11 |
| Processor | x64 (Intel/AMD) or ARM64 |
| Rights | No administrator rights needed |
| Runtime | Nothing to install — .NET is included in the installer |

## Download and install

1. Open the **[latest release](../../releases/latest)** and download the MSI for your PC:

   | File | For |
   |---|---|
   | `Perimeter-<version>-win-x64.msi` | Almost every PC (Intel or AMD processor) |
   | `Perimeter-<version>-win-arm64.msi` | ARM PCs (for example Snapdragon laptops) |

   Not sure? Open **Settings › System › About** and look at *System type*.

2. *(Optional)* Check the download against `SHA256SUMS.txt` from the same release:

   ```powershell
   Get-FileHash .\Perimeter-<version>-win-x64.msi -Algorithm SHA256
   ```

3. Run the MSI. It installs for your user only, into `%LocalAppData%\Programs\Perimeter`, with no administrator
   prompt. It adds a Start menu shortcut, starts Perimeter when setup finishes, and sets Perimeter to start when you
   sign in (you can turn that off in Settings › General).

4. **"Windows protected your PC"?** The installers are not code-signed yet, so Microsoft Defender SmartScreen may
   warn about an unrecognised app. Choose **More info**, then **Run anyway**. If the file was blocked after download,
   right-click it › **Properties** › tick **Unblock** › **OK**.

> On PCs with **Smart App Control** turned on, unsigned apps cannot be allowed one by one. Perimeter can only run
> there once releases are signed.

## First steps

1. Find the Perimeter icon in the notification area (system tray) and choose **New zone** or **Draw new zone…**.
2. Drag desktop icons into the zone. The first time, Perimeter asks whether it may move desktop icons under zones —
   this only changes where Explorer shows the icon, never the file.
3. Right-click a zone's title for its menu; double-click the title to rename it.
4. Open **Settings…** from the tray menu for language, startup, shortcuts, sorting rules and more.

## Updating

Perimeter checks for a new version at most once a day and shows a notification when one is available. Click it to
download the new MSI, then run it: it upgrades in place, keeps your zones and settings, and closes and restarts
Perimeter for you. You can also use **Settings › Advanced › Updates › Check now**, or turn the automatic check off
there.

Installing an older version over a newer one is blocked.

## Uninstalling

**Settings › Apps › Installed apps › Perimeter › Uninstall** (Windows 10: *Apps & features*). No administrator
prompt appears.

The uninstaller closes Perimeter first, so every desktop icon comes back on screen, then removes the program, its
Start menu shortcut and its sign-in entry. **Your zones and settings are kept** (`%AppData%\Perimeter` and
`%LocalAppData%\Perimeter`), so reinstalling brings them back. To remove them as well, delete those two folders by
hand after uninstalling.

## Privacy

- No account, no telemetry, no analytics.
- The only network request is the update check: one plain download of
  `releases/latest/download/latest.json` from this repository, at most once a day. It sends no identifiers and no
  cookies, only the header `User-Agent: Perimeter/<version>`. As with any web request, GitHub sees your IP address.
- Turn it off in **Settings › Advanced › Updates**.
- Logs stay on your PC in `%LocalAppData%\Perimeter\logs` (seven days are kept).

## Your files are safe

Perimeter never moves, renames or deletes your files. Zones only change **where Explorer draws an icon**. When
Perimeter exits, every icon returns to the desktop. **Restore all desktop icons** in the tray menu does the same at
any time.

## Troubleshooting

| Problem | What to do |
|---|---|
| Icons missing from the desktop after a crash or power cut | Start Perimeter again, then tray › **Exit**. Without Perimeter: right-click the desktop › **View** › turn on **Auto arrange icons** (this also rearranges your other icons). |
| "Shortcut already in use" | Another app owns Ctrl+Alt+Space. Open Settings › Overlay and press a different combination. |
| Zones off-screen after changing monitors | Tray › **Move all zones to primary monitor**, or restore a snapshot from tray › **Snapshots…**. |
| Setup is blocked | See step 4 of [Download and install](#download-and-install). |

Logs: **Settings › Advanced › Logs**.

## Reporting a problem

Please include:

- your Perimeter version (Settings › Advanced) and Windows version (`winver`);
- what you did, what you expected and what happened;
- today's log file from `%LocalAppData%\Perimeter\logs`. Logs contain file names from your desktop; remove anything
  you would rather not share.

Perimeter is beta software built by a single developer. Thank you for testing it.

---

<sub>License: not yet chosen. Until a license is published, the installers are provided for personal testing only.</sub>
