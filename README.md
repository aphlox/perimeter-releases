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
  <img src="docs/images/zones-overview.png" alt="Five Perimeter zones on a desktop: Programs, a Files zone with Documents and Archives tabs, Pictures, a rolled-up Folders zone and Media" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download the latest version</b></a> ·
  <a href="CHANGELOG.md">What's new</a> ·
  <a href="README.tr.md">Türkçe</a>
</p>

---

> **This repository contains release files only** — the MSI installers, their checksums and `latest.json`, the
> manifest Perimeter reads to tell you a new version is out. The source code is kept private for now.

## Contents

- [Features](#features)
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

### Zones that live on the desktop

A zone is a translucent, resizable area drawn on the desktop layer, behind every window. Drag icons into it and they
stay there through Explorer restarts, reboots, sleep, and monitor or resolution changes.

- Move, resize and rename zones; double-click the title to rename.
- **Tabs:** split one zone into several pages, such as *Documents* and *Archives*.
- **Roll up:** collapse a zone to its title bar and open it again with a click.
- Sort the icons inside a zone by name, type, date or size, or arrange them by hand.

### Folder Windows

<img src="docs/images/folder-window-details.png" alt="A Folder Window showing a Projects folder in Details view with name, date, type and size columns" width="100%">

A Folder Window shows any folder (local, OneDrive or a network share) live on the desktop. New and deleted files
appear immediately. Choose icon, list or details view, sort by any column, and filter with patterns such as
`*.pdf;*.zip`. Open, drag out, rename or use the normal Windows right-click menu, as in Explorer.

### Make each zone your own

<img src="docs/images/appearance-editor.png" alt="The Appearance window for the Programs zone, with background colour, opacity, corner radius, icon size, icon tint and a live preview" width="100%">

Each zone has its own colour, opacity, corner radius, icon size, icon tint and title style, with a live preview while
you change them. **Apply to all zones…** copies a look to every zone, and **Make default** uses it for new ones.

### Fade icons and match the wallpaper

<img src="docs/images/fade-and-wallpaper.png" alt="Three zones side by side: a normal zone, a zone with faded icons and a zone whose colour comes from the wallpaper behind it" width="100%">

- **Fade icons:** a zone's icons stay faded until the pointer is over it, so a busy desktop looks calm.
- **Match color to wallpaper:** the zone picks its colour from the part of the wallpaper behind it and updates when
  the wallpaper changes.

Both are in the zone's **⋯** menu and in the Appearance window.

### Sorting rules

<img src="docs/images/rules-preview.png" alt="The Preview changes window listing desktop items, the zone each goes to and the rule that matched it" width="100%">

New desktop items go to the right zone automatically, by extension, name, shortcut target, date or size.
**Organize by type** sets up sensible zones in one step. Before anything moves, Perimeter shows a preview where you
choose which items to put into zones, and takes a snapshot first so you can undo it.

### Quick-hide and overlay

<img src="docs/images/overlay.png" alt="Zones shown above a dimmed application window" width="100%">

- **Quick-hide:** double-click an empty spot on the desktop to hide every zone and icon; double-click again to bring
  them back.
- **Overlay:** press **Ctrl+Alt+Space** to bring your zones above all windows, open what you need, then go straight
  back to work.

### Settings

<img src="docs/images/settings.png" alt="The Settings window on its General page" width="100%">

One window with pages for General (language, start with Windows), Zones, Rules, Overlay, Quick-hide and
Advanced (updates, logs).

- **Snapshots, export and import** (tray › Snapshots…): automatic layout snapshots, and layouts you can move to another PC.
- **English and Turkish**, switchable without a restart.
- **Light on resources:** about 0 % CPU when idle and under 100 MB of memory with ten zones.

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
