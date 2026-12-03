# Changelog

Versions are `1.0.N`; `N` grows with every build. Each entry lists what changed for users.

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
