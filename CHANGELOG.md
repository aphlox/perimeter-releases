# Changelog

Versions are `1.0.N`; `N` grows with every build. Each entry lists what changed for users.

## 1.0.8107 — 2026-12-04

- New: **Border opacity and thickness**. In a zone's Appearance window you can set how visible the zone's border is
  and how thick it is (none, 1, 2 or 3 px). Both are included in **Make default** and **Apply to all zones**.
- New: double-clicking the desktop now **fades** the zones out and back in instead of hiding them at once. With
  Windows animations turned off, they still hide instantly.
- Fixed: moving an icon to another tab of the same zone only worked with a quick release on the tab's name. Now you
  can wait on the tab until it opens and drop the icon on its name or inside the tab.
- Fixed: icons moved from one tab to another could stay faded on the new tab.

## 1.0.8101 — 2026-12-04

- New: **Fade icons**. A zone's icons stay faded until the pointer is over the zone. Turn it on in the zone's
  **⋯** menu or in the Appearance window, where you also set how faint they are.
- New: **Match color to wallpaper**. A zone takes its colour from the wallpaper behind it and updates when the
  wallpaper changes or the zone moves. Also in the **⋯** menu and the Appearance window.
- Fixed: some icons (for example Steam, Riot Client, Recycle Bin and This PC) had rough, light edges inside zones.
  They now look as smooth as on the desktop.
- Fixed: a desktop icon outside the zones could jump back to its old place after you moved it. It now stays where
  you drop it. With **Align icons to grid** on, it snaps to the nearest free grid cell, as Windows does.
- Fixed: double-clicking the desktop to hide everything did nothing on PCs with a full-screen overlay running, such
  as a GPU performance overlay.
- Changed: Perimeter now draws with the processor by default, which keeps its memory use low on PCs whose graphics
  driver holds on to memory. To draw with the graphics card instead, turn on **Use GPU rendering** in
  Settings › Advanced.
- New: if another program already uses **Ctrl+Alt+Space**, Perimeter picks a free shortcut instead and tells you
  which one.
- New: Perimeter warns you when another desktop organizer is running, because two organizers moving the same icons
  fight each other.

## 1.0.8081 — 2026-12-03

- Fixed: when Perimeter closed (or was updated or uninstalled), desktop icons could come back next to their old
  places instead of exactly on them, pushing other icons along a row. Every icon now returns to its own place. Only
  an icon whose place is now taken by another icon moves, to the nearest free spot.

## 1.0.8079 — 2026-12-03

- Fixed: moving a desktop icon that is not in a zone could bring every icon that is in a zone back onto the desktop
  for up to a minute. Perimeter now notices this within a few seconds and tidies them away again.
- Fixed: after **Organize by type** (or applying sorting rules by hand) the icons stayed visible on the desktop,
  because Perimeter never asked whether it may hide them. It now asks once.
- New: a short welcome on first start offers **Organize by type**, an empty zone, or nothing.
- Fixed: the Appearance window could run past the bottom of the screen and hide its Save and Cancel buttons. It now
  always fits on screen and scrolls when needed.

## 1.0.8076 — 2026-12-03

- Fixed: closing a zone's Appearance window with the **X** button crashed Perimeter and left desktop icons hidden
  until it was started again.
- If Perimeter ever does crash, it now puts the desktop icons back on screen before it closes.

## 1.0.8073 — 2026-12-03

First public test release.

- Per-user MSI installer for x64 and ARM64: no administrator prompt, Start menu shortcut, in-place upgrades that
  keep your zones and settings, and an uninstaller that brings every desktop icon back and keeps your data.
- Perimeter starts when you sign in after a fresh install (Settings › General to turn it off). Silent installs can
  opt out with `msiexec /i Perimeter-1.0.8073-win-x64.msi AUTOSTART=0`.
- Update notice: a once-a-day check that shows a notification when a newer version is published here.
- Settings › Advanced › Updates with **Check now**.
