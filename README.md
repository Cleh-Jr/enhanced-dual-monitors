# Enhanced Dual Monitors

A unified **Windhawk** mod that transforms Windows extended multi-monitor mode into a true **dual-primary desktop** — giving every monitor its own complete taskbar controls, independent app launching/minimizing, active-display shell flyouts, per-monitor `Alt+Tab`, and per-monitor `Win+D`.

---

## Features

### 1. Native Secondary Taskbar System Tray & Action Center
- Embeds real native Win32 `WS_CHILD` controls directly inside `Shell_SecondaryTrayWnd` while keeping native **Start**, **Search**, **Task View**, and **Clock** completely intact:
  - **Left of the Clock**: Notification overflow chevron (`^`) and live promoted/system tray icons (Ethernet, Volume, Steam, **EarTrumpet**, etc.) with native hover states, per-monitor tooltips, and zero-warp click & bounding-rect routing.
  - **Right of the Clock**: **Action Center** button (with unread / Focus Assist indicator) and **Show Desktop** edge strip.
- Automatically adjusts `WorkerW` layout without overlapping buttons and respects fullscreen apps/games.

### 2. Independent Taskbar per Monitor
- Filters taskbar buttons by monitor (`monitor`, `primaryAll`, or `all`), with support for independent pinned apps or shared pins (`everywhere` / `perTaskbar`), custom per-monitor button ordering, per-monitor `.lnk` properties, and drag-and-drop pinning across monitors.
- `focusScope: thisMonitor` lets each monitor focus, minimize, restore, or launch instances independently.

### 3. Per-Monitor App Launch & Window Isolation
- Routes newly launched applications from taskbar pins, **Start Menu**, **Search**, or secondary taskbar context menus (including elevated **Task Manager** / `Ctrl+Shift+Esc`) directly onto the monitor where they were launched, with automatic work-area & DPI clamping across mixed resolutions and negative coordinates.

### 4. Active-Display Shell Flyouts
- Opens **Start Menu** (`Win`), **Search** (`Win+S`), **Action Center** (`Win+A` & tray button), **Project** (`Win+P`), **Connect** (`Win+K`), **Tray Overflow** (`^`), and tray flyouts on the active monitor with full work-area height & DPI scaling.

### 5. Per-Monitor `Alt+Tab` & `Win+Alt+Tab`
- `Alt+Tab` filters and shows windows for the active monitor (including minimized windows), while `Win+Alt+Tab` remains configurable for an all-monitors overview.

### 6. Per-Monitor `Win+D` (Show Desktop)
- `Win+D` and the secondary Show Desktop strip toggle only the windows on the active monitor while preserving `WS_EX_TOPMOST` overlays and respecting custom ignore rules.

---

## Compatibility

- **TaskbarX**: Compatible — Enhanced Dual Monitors preserves the native `WorkerW` / `MSTaskListWClass` structure on secondary taskbars and trims only its right edge cleanly for the embedded tray controls, so TaskbarX icon centering and taskbar styling continue working smoothly alongside this mod.
- **EarTrumpet**: Full dual-monitor support — EarTrumpet's tray icon renders live with tooltips and zero-warp clicks on secondary taskbars, and its volume flyout opens and docks cleanly above the taskbar on whichever display you click (both expanded and compact views).
- **Taskbar Clock Customization**: Compatible — the native secondary `ClockButton` is never hidden or replaced, so custom clock formats render natively on every monitor.
- **Standalone Windhawk Mods**: Avoid running overlapping standalone mods at the same time (`taskbar-independent-per-monitor`, `taskbar-primary-on-secondary-monitor`, `start-menu-open-location`, `action-center-active-display`, `alt-tab-per-monitor`, `win-d-per-monitor`).

---

## Requirements & Installation

1. Requires **Windows 10 (x86-64, verified on Build 19045 / 22H2)** or **Windows 11 (x86-64)**.
2. Enable **Settings → Personalization → Taskbar → Multiple displays → Show taskbar on all displays**.
3. Open [Windhawk](https://windhawk.net/), create/install `Enhanced Dual Monitors`, download and copy the contents of [`enhanced-dual-monitors.wh.cpp`](enhanced-dual-monitors.wh.cpp) (or [dist/enhanced-dual-monitors.wh.cpp](dist/enhanced-dual-monitors.wh.cpp)), paste it into the mod editor, and compile.

---

## Project Structure & Local Build

```text
enhanced-dual-monitors/
├── src/
│   ├── main.cpp                         # Windhawk metadata, README, settings, and hook dispatch
│   ├── common/edm_common.hpp            # Shared settings, geometry, PE .shared state, bridges
│   └── modules/
│       ├── secondary_taskbar_clone.hpp  # Native WS_CHILD tray & Action Center + Zero-Warp engine
│       ├── shell_flyouts.hpp            # Active-display flyouts (UWP, Action Center, EarTrumpet)
│       ├── taskbar_independent.hpp      # Per-monitor buttons, pins & ordering
│       ├── window_desktop_isolation.hpp # Per-monitor launch isolation & Taskmgr placement
│       ├── alt_tab_per_monitor.hpp      # Per-monitor Alt+Tab switcher
│       └── win_d_per_monitor.hpp        # Per-monitor Win+D toggle
├── scripts/build_mod.py                 # Bundles src/ into dist/enhanced-dual-monitors.wh.cpp
├── dist/enhanced-dual-monitors.wh.cpp   # Ready-to-publish single-file Windhawk mod
├── tests/edm_unit_tests.cpp             # Standalone geometry & queue unit tests (85 checks)
├── LICENSE                              # MIT License
└── README.md
```

### Build & Test Commands

```powershell
# 1. Bundle modular sources into dist/enhanced-dual-monitors.wh.cpp
py scripts/build_mod.py

# 2. Run unit tests
& "C:\Program Files\Windhawk\Compiler\bin\clang++.exe" -target x86_64-w64-windows-gnu -std=c++20 -O2 -static -Wall -Wextra -DUNICODE -D_UNICODE -DWINVER=0x0A00 -D_WIN32_WINNT=0x0A00 -DNTDDI_VERSION=0x0A00000B tests/edm_unit_tests.cpp -o build/edm_unit_tests.exe
.\build\edm_unit_tests.exe
```

## Why This Mod Exists

Existing standalone mods address single pieces of multi-monitor usability, but combining them can introduce hook conflicts, missing notification tray/Action Center controls on secondary taskbars, or clipped flyouts on mixed-resolution displays. **Enhanced Dual Monitors** brings unique new functionality and a unified architecture:

- **Native `WS_CHILD` Secondary System Tray & Action Center**: Adds real Win32 child controls (`^` overflow, promoted/system tray icons with hover & tooltips on the secondary display, Action Center button, and Show Desktop strip) directly into `Shell_SecondaryTrayWnd`, preserving native Start, Search, Task View, and `ClockButton` without DWM mirroring or cursor warping.
- **Dual-Monitor EarTrumpet & Windows 10 Action Center Sizing**: Re-anchors **EarTrumpet** cleanly above the clicked taskbar (expanded or compact) and hooks `CActionCenterExperienceManager::GetViewPosition` so Action Center quick actions adapt cleanly to mixed monitor heights.
- **TaskbarX Compatibility & Elevated Task Manager Support**: Preserves `WorkerW`/`MSTaskListWClass` for **TaskbarX** and places elevated `Taskmgr.exe` windows directly on the monitor where they were launched.
- **Unified Multi-Monitor Workflow**: Coordinates independent taskbar buttons/pins, per-monitor app launch isolation, active-display shell flyouts, per-monitor `Alt+Tab`, and per-monitor `Win+D` under shared state.

---

## Credits & Acknowledgments

This project gratefully credits and builds upon MIT-licensed work from the Windhawk community:

- **`taskbar-independent-per-monitor`** by **[2ndSky95](https://github.com/2ndSky95)** — MIT License
- **`alt-tab-per-monitor`** by **[L3r0y](https://github.com/L3r0yThingz)** — MIT License
- **`win-d-per-monitor`** by **[easyatm](https://github.com/easyatm)** — MIT License
- **`start-menu-open-location`** by **[m417z](https://github.com/m417z)** — MIT License
- **`action-center-active-display`** by **[ereinaimer](https://github.com/ereinaimer)** — MIT License
- **`taskbar-primary-on-secondary-monitor`** by **[m417z](https://github.com/m417z)** — MIT License (inspiration)

---

## License

[MIT License](LICENSE)
