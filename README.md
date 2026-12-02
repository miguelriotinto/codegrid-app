<p align="center">
  <img src="assets/readme/icon.png" width="128" alt="Code[Grid] app icon">
</p>

<h1 align="center">Code[Grid]</h1>

<p align="center">
  <b>Hyprland-style tiling for your Mac.</b><br>
  Windows arrange themselves. Your keyboard moves them.
</p>

<p align="center">
  <a href="https://github.com/miguelriotinto/codegrid-app/releases/latest"><img src="https://img.shields.io/badge/Download_for_Mac-notarized_DMG-black?style=for-the-badge&logo=apple" height="40" alt="Download for Mac"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-26%2B-black" alt="macOS 26 or later">
  <img src="https://img.shields.io/badge/network-none-green" alt="No network access">
  <img src="https://img.shields.io/badge/data%20collected-none-green" alt="No data collected">
</p>

---

Code[Grid] is a minimalist tiling window manager for macOS. It works the way Hyprland does: open a window and it takes its place in the layout, splitting the space with the windows already there. Move focus, swap windows, flip splits, and send windows to other workspaces with the same keys you use in Hyprland.

There are no borders, overlays, or animations. The only thing on screen is a small icon in the menu bar.

## How it works

Press **⌥K** (the leader), then a key. Code[Grid] calls this grid mode. Arrow keys repeat while grid mode is on. Any other key does one thing and ends it. Grid mode also ends after 1.5 seconds without a key. The menu bar icon fills in while it's on.

| After ⌥K | Does |
|---|---|
| ← → ↑ ↓ | Focus the window in that direction (crosses monitors) |
| ⇧ + arrow | Swap with that window, or move to the next monitor |
| 1 … 0 | Switch to workspace 1–10 |
| ⇧1 … ⇧0 | Move the window to workspace 1–10 and follow it |
| [ / ] | Left half / right half |
| U I N M | Top-left, top-right, bottom-left, bottom-right quarter |
| F | Fullscreen inside the layout (F again to go back) |
| J | Flip the split |
| = / - | Grow / shrink the window's share |
| V | Float or tile the window |
| S / ⇧S | Show the scratchpad / send the window to it |
| C | Close the window |
| Q / E | Open Terminal / Finder |
| R | Retile the workspace |
| P | Pause or resume Code[Grid] |

Every key can be changed in Settings, and so can the leader. ⌥K was chosen so it doesn't clash with Code[Whisper] or Code[Dock].

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/settings-dark.png">
    <img src="assets/readme/settings-light.png" width="520" alt="Code[Grid] Settings: leader, grid mode timeout, gaps, terminal, open at login">
  </picture>
</p>

## What it does

- **Tiles automatically.** Each new window splits the focused one along its longer side, with Hyprland's gaps (5 pt between windows, 20 pt at the edges).
- **Ten workspaces.** A workspace opens on the monitor you're using, so one monitor can hold several. Windows on hidden workspaces are tucked into a corner, never closed.
- **Multiple monitors.** Focus and windows move across at the screen edge. Unplug a monitor and its windows come over; plug it back in and they go home.
- **Stubborn apps.** Apps that refuse to shrink get a wider split. Native fullscreen apps, Finder tabs, and apps that stop responding are left alone.
- **Floating and rules.** Dialogs and small windows float by themselves. Set any app to always float or always tile.
- **Never loses a window.** Quitting, pausing, or even a crash puts every hidden window back on screen.

## What it doesn't do

- **Native macOS Spaces.** Code[Grid] has its own workspaces. Use one desktop per display.
- **Mac App Store.** macOS doesn't let sandboxed apps move other apps' windows, so Code[Grid] is only available here.
- **Animations, borders, highlights.** By design.

## Download

**[Download the latest version](https://github.com/miguelriotinto/codegrid-app/releases/latest)**. It's `CodeGrid-<version>.dmg` under *Assets*.

Drag Code[Grid] onto Applications and open it from there. It's signed with Developer ID and notarized by Apple. It needs macOS 26 or later, on Apple silicon or Intel.

On first launch Code[Grid] asks for **Accessibility** permission (System Settings › Privacy & Security › Accessibility). It starts working the moment you allow it.

## Privacy

Code[Grid] makes no network connections and collects nothing. See the [privacy policy](https://miguelriotinto.github.io/codegrid-app/privacy).

## Support

[miguelriotinto.github.io/codegrid-app](https://miguelriotinto.github.io/codegrid-app/)
