# Changelog

Versions are `1.0.N`; `N` grows with every build. Each entry lists what changed for users.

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
