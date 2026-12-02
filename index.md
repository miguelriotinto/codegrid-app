---
title: Code[Grid] Support
---

# Code[Grid] Support

Code[Grid] is a minimalist, Hyprland-style tiling window manager for macOS.

Questions, problems, or ideas: write to **[miguel.rio.tinto@gmail.com](mailto:miguel.rio.tinto@gmail.com)**. We usually reply within two working days.

## Getting started

1. Download `CodeGrid-<version>.dmg` from [Releases](https://github.com/miguelriotinto/codegrid-app/releases/latest).
2. Open the DMG and drag Code[Grid] to Applications.
3. Open Code[Grid] from Applications.
4. Allow Accessibility when asked (System Settings › Privacy & Security › Accessibility). Your windows tile right away.

## Keys

Press **⌥K**, then:

| Key | Does |
|---|---|
| ← → ↑ ↓ | Focus in that direction |
| ⇧ + arrow | Move the window one cell |
| ⌥ + arrow | Expand the window one cell |
| ⌥⇧ + arrow | Shrink the window one cell |
| 1 … 0 | Switch workspace |
| ⇧1 … ⇧0 | Move window to workspace and follow |
| ⌥1 … ⌥0 | Send window to workspace and stay |
| [ / ] | Left / right column |
| U I N M | Corner cells |
| F | Fullscreen |
| V | Float or tile |
| S / ⇧S | Scratchpad |
| C | Close window |
| Q / E | Terminal / Finder |
| R | Retile |
| P | Pause or resume |

Change any key, and the leader itself, in Settings (⌘, from the menu bar icon).

## If something looks off

- **Nothing tiles at all.** Open System Settings › Privacy & Security › Accessibility, switch Code[Grid] off and on again, and wait a second.
- **A window is in the wrong place.** Press ⌥K, then R to retile the workspace.
- **Something else.** Copy `~/Library/Application Support/CodeGrid/state.txt` into your email. It says what Code[Grid] thinks each workspace holds.

[Privacy Policy](privacy.html)
