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

<p align="center">
  <img src="assets/readme/hero.png" width="860" alt="Code[Grid] on a 3 × 3 grid: TextEdit, Terminal and Finder tiled side by side in three columns, with no borders or overlays">
</p>

---

Code[Grid] is a minimalist tiling window manager for macOS. It works the way Hyprland does: open a window and it takes its place in the layout, splitting the space with the windows already there. Every window sits on whole cells of a grid, so layouts stay tidy on any screen. Move focus, swap windows, flip splits, and send windows to other workspaces with the same keys you use in Hyprland.

There are no borders, overlays, or animations. The only thing on screen is a small icon in the menu bar.

## How it works

Press **⌥K** (the leader), then a key. Code[Grid] calls this grid mode. Arrow keys, with or without ⇧, ⌥ or ⌥⇧, repeat while grid mode is on. Any other key does one thing and ends it. Grid mode also ends after 1.5 seconds without a key. The menu bar icon fills in while it's on.

| After ⌥K | Does |
|---|---|
| ← → ↑ ↓ | Focus the window in that direction (crosses monitors) |
| ⇧ + arrow | Move the window one cell that way (at the screen edge, to the next monitor) |
| ⌥ + arrow | Expand the window one cell that way |
| ⌥⇧ + arrow | Shrink the window one cell from that side |
| 1 … 0 | Switch to workspace 1–10 |
| ⇧1 … ⇧0 | Move the window to workspace 1–10 and follow it |
| ⌥1 … ⌥0 | Send the window to workspace 1–10 and stay |
| [ / ] | Left column / right column (a half on 2 × 2, a third on 3 × 3) |
| U I N M | Top-left, top-right, bottom-left, bottom-right cell |
| F | Fullscreen inside the layout (F again to go back) |
| V | Float or tile the window |
| S / ⇧S | Show the scratchpad / send the window to it |
| C | Close the window |
| Q / E | Open Terminal / Finder |
| R | Retile the workspace |
| P | Pause or resume Code[Grid] |

**⌃⌥R** retiles the workspace directly, without the leader.

Every key can be changed in Settings, and so can the leader. ⌥K was chosen so it doesn't clash with Code[Whisper] or Code[Dock].

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/settings-dark.png">
    <img src="assets/readme/settings-light.png" width="520" alt="Code[Grid] Settings: leader, retile shortcut, grid mode timeout, display grids, gaps, terminal, open at login">
  </picture>
</p>

## Grids

Each display is divided into a fixed grid: **3 × 3** on large displays (2560 pt wide or more) and **2 × 2** on laptops. Every tiled window takes a rectangle of whole cells, and together they fill the grid. Code[Grid] asks which grid you want for each display the first time it starts; change it any time in Settings › General › Displays. The choice follows the display, wherever you arrange it.

A new window takes half of the largest window's cells. On 3 × 3, one window fills the screen, two share it two-thirds and one-third, three are three columns, and a fourth takes one cell of a column. Whatever you do to a window (move it, expand or shrink it, drag an edge, a corner or its title bar), it lands on whole cells and the other windows rearrange around it, moving as little as possible. Dragging snaps to the nearest cell line. When no cell is free, a window floats until one opens up.

## What it does

- **Tiles automatically.** Each new window splits the largest one along its longer side, on whole cells, with Hyprland's gaps (5 pt between windows, 20 pt at the edges).
- **Ten workspaces.** A workspace opens on the monitor you're using, so one monitor can hold several. Windows on hidden workspaces are tucked into a corner, never closed.
- **Multiple monitors.** Focus and windows move across at the screen edge. Unplug a monitor and its windows come over; plug it back in and they go home.
- **Stubborn apps.** Apps that refuse to shrink get a larger span, a cell at a time; if none is big enough, they float. Native fullscreen apps, Finder tabs, and apps that stop responding are left alone.
- **Floating and rules.** Dialogs and small windows float by themselves. Set any app to always float or always tile.
- **Never loses a window.** Quitting, pausing, or even a crash puts every hidden window back on screen.

## What it doesn't do

- **Native macOS Spaces.** Code[Grid] has its own workspaces. Use one desktop per display.
- **Mac App Store.** macOS doesn't let sandboxed apps move other apps' windows, so Code[Grid] is only available here.
- **Animations, borders, highlights.** By design.

## Install

**[Download the latest version](https://github.com/miguelriotinto/codegrid-app/releases/latest)**. It's `CodeGrid-<version>.dmg` under *Assets*.

Drag Code[Grid] onto Applications and open it from there. It's signed with Developer ID and notarized by Apple. It needs macOS 26 or later, on Apple silicon or Intel.

On first launch Code[Grid] asks for **Accessibility** permission (System Settings › Privacy & Security › Accessibility). It starts working the moment you allow it.

## Privacy

Code[Grid] makes no network connections and collects nothing. 
- **No network access.** Code[Grid] never connects to the internet.
- **Window positions and settings** stay on your Mac, in `~/Library/Application Support/CodeGrid/`.
- No accounts, no analytics, no ads, no tracking.

Read the full [Privacy Policy](https://miguelriotinto.github.io/codegrid-app/privacy.html).

## Questions

<details>
<summary><b>Nothing tiles at all</b></summary>

Open System Settings › Privacy & Security › Accessibility, switch Code[Grid] off and on again, and wait a second. Code[Grid] needs to be in Applications and opened from there.
</details>

<details>
<summary><b>A window is in the wrong place</b></summary>

Press **⌥K**, then **R** to retile the workspace, or press **⌃⌥R**.
</details>

<details>
<summary><b>Why isn't it on the Mac App Store?</b></summary>

macOS doesn't let sandboxed apps move other apps' windows, so Code[Grid] ships as a notarized download.
</details>

<details>
<summary><b>How do I uninstall Code[Grid]?</b></summary>

Quit it from the menu bar icon (every hidden window comes back on screen), then drag Code[Grid] from Applications to the Bin.
</details>

## Support

Questions, problems, or ideas? Write to **[miguel.rio.tinto@gmail.com](mailto:miguel.rio.tinto@gmail.com)**, or see the [Support page](https://miguelriotinto.github.io/codegrid-app/). Release notes are in [Releases](https://github.com/miguelriotinto/codegrid-app/releases).

---

<p align="center">
  <sub>Part of the Code[] family:
  <a href="https://github.com/miguelriotinto/codewhisper-app">Code[Whisper]</a> ·
  <a href="https://github.com/miguelriotinto/CodeRelay">Code[Relay]</a> ·
  <a href="https://github.com/miguelriotinto/homebrew-codeproxy">Code[Proxy]</a> ·
  <a href="https://github.com/miguelriotinto/codemark-app">Code[Mark]</a> ·
  <a href="https://github.com/miguelriotinto/codelock-app">Code[Lock]</a> ·
  <a href="https://github.com/miguelriotinto/codegrid-app">Code[Grid]</a> ·
  <a href="https://github.com/miguelriotinto/codedock-app">Code[Dock]</a></sub>
</p>
