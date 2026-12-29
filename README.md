<div align="center">

<img src="assets/bloodtoys-icon.png" alt="BloodToys" width="112">

# BloodToys

[![BloodPkg](https://bloodpkg.org/badge/hughnonymous/bloodtoys.svg)](https://bloodpkg.org/pkg/hughnonymous/bloodtoys/)

PowerToys and TranslucentTB as one native Windows 11 app, written in Blood.

</div>

PowerToys usually runs around a dozen background processes and half a gigabyte of RAM for everyday desktop tools. TranslucentTB adds another 85 MB on top of that just to clear the taskbar. BloodToys folds the modules you use every day into a single Windows 11 GUI executable written in [Blood](https://github.com/anomalyco/blood), sitting around 12 MB of working-set memory in local smoke runs with no background console window.

The UI draws directly on Direct3D 12 and DirectWrite through Blood's `pkg/ui`. Floating panels fall back to opaque OLED dark fills on Windows while `pkg/ui` does not yet expose native Acrylic backdrops on Win32. System integration calls Windows DLLs straight from `.blood` with no WebView2, Electron, .NET runtime, or custom C glue in this repo.

> [!NOTE]
> BloodToys `v0.2.0` targets Windows 11 x86-64 on pre-alpha Blood `0.0.25`. Prebuilt binaries are published on [GitHub Releases](https://github.com/HughNonymous/BloodToys/releases). Layouts, CLI flags, and config keys may still change between `0.x` releases.

## Screenshots

Rendered on Windows 11 with Direct3D 12 and DirectWrite.

| Control Hub | Command Palette |
| --- | --- |
| ![Control Hub overview](docs/screenshots/hub-overview.png) | ![Command Palette fuzzy search](docs/screenshots/command-palette.png) |

| Window Zones Grid Creator | Window Zones Canvas Creator |
| --- | --- |
| ![Window Zones Grid Creator](docs/screenshots/zone-editor.png) | ![Window Zones Canvas Creator](docs/screenshots/zone-creator-canvas.png) |

| Multi-Zone Drag Span | Color Picker |
| --- | --- |
| ![Multi-Zone Drag Span](docs/screenshots/zones-overlay-span.png) | ![Color Picker inspector](docs/screenshots/color-inspector.png) |

| Peek | PowerRename |
| --- | --- |
| ![Peek FLAC waveform](docs/screenshots/peek-flac.png) | ![PowerRename live preview](docs/screenshots/power-rename.png) |

## What it replaces

| Module | Replaces | Scope |
| --- | --- | --- |
| Taskbar | TranslucentTB | Dynamic clear, blur, acrylic, and opaque states across desktop, maximized windows, Start, Search, battery saver, and fullscreen, with read-only TranslucentTB config import |
| Window zones | FancyZones | Interactive Grid and Canvas layout creator (draggable dividers, 8 resize handles, split/merge, 64-step undo/redo, per-monitor layouts), Shift+Drag, auto-show, right-click toggle, middle-click and Ctrl multi-zone spanning, Escape cancel, DWM shadow math, `restore_size`, same-zone window switching, and read-only PowerToys FancyZones import (`custom-layouts.json`, `applied-layouts.json`, `settings.json`) |
| Command palette | PowerToys Run & Command Palette | Global-hotkey launcher with Smith-Waterman fuzzy search across Start Menu apps, open windows, Steam games, files, commands, and an exact calculator |
| Always on Top | AlwaysOnTop | Global hotkey pin toggle with a rounded accent border that steps aside for fullscreen windows |
| Color Picker | ColorPicker | Per-monitor click-capturing pixel loupe with HEX, RGB, HSL, OKLCH, linear sRGB, Display P3, ACEScg, shade strip, and WCAG 2.1 contrast |
| Utilities | Peek, Awake, PowerRename, Image Resizer | Quick preview for images, SVG, Markdown, syntax-highlighted code, and streaming FLAC audio; keep-awake timer; regex bulk rename with handle-verified NTFS moves and rollback; parallel Lanczos3 image resizing |

## Performance

Measured on an optimized `--release --opt=3 --lto=thin` Windows 11 x86-64 binary (`bloodtoys.exe --bench` and `--smoke`, 9.5 MB single GUI executable):

- **Memory and idle load.** About 12 MB working set in smoke runs, 0 redraws per second while idle, and 0 taskbar probes per second in safe-test mode.
- **Cold UI startup.** About 2.6 ms to first interactive frame (`init_live`), with launcher catalog indexing running asynchronously off the UI thread and folder watching attached after the first frame.
- **Live desktop polling.** About 86 ns empty WinEvent queue poll (zero syscalls, zero allocations) and ~121 µs lightweight foreground/tray heartbeat probe.
- **Command Palette search.** About 13.5 µs per fuzzy query across a live 666-entry desktop catalog, and 144 µs across 10,000 entries using parallel SoA arrays, ASCII bitmasks, SSE2 subsequence filtering, and branch-and-bound Smith-Waterman pruning.
- **Bulk tools and media.** 0.14 µs header-only image dimension probes when queueing files in Image Resizer (over 9,000x faster than decoding full pixels), 615 µs for a 1,000-file PowerRename dependency chain, 248 µs for large Markdown previews, and persistent `CreateDIBSection` capture with pixel-diff skipping in Color Picker.

## Architecture

All code in this repository is `.blood`. Pure logic lives in `caps: []` workspace packages (`core/taskbar`, `core/zones`, `core/launcher`, `core/color_peek`, `core/utilities`) with zero OS access, tested with `blood test` and `pkg/verify` property checks.

The Windows adapter (`win32`) binds `user32`, `dwmapi`, `gdi32`, `kernel32`, `comdlg32`, `shell32`, and `ole32` directly through Blood `extern service` declarations. The UI kit (`ui_kit`) and desktop runtime (`app`) render every window, panel, and overlay through `pkg/ui`.

Settings persist to `%LOCALAPPDATA%\BloodToys\config.toml`, including custom or imported zone layouts and taskbar rule overrides, with live file watching on external edits.

## Safety

Tools that touch the taskbar, window positions, and filenames should never leave Windows in a broken state.

- BloodToys never alters, disables, or writes to existing PowerToys or TranslucentTB installs. Imports are read-only.
- Default launch runs in safe-test mode: taskbar changes stay dry-run until you enable Live mode, and shortcuts bind to `Ctrl+Alt+Shift+*` so they do not collide with PowerToys.
- Nothing touches `HKLM` or registers a Windows startup entry unless you opt in.
- Input never passes through blocking low-level keyboard hooks (`WH_KEYBOARD_LL`). Shortcuts use `RegisterHotKey` bound to the app window, and window tracking uses non-blocking `SetWinEventHook`.
- PowerRename checks NTFS file identities on open handles before renaming with non-replacing `FileRenameInfo`, and reverses completed moves if a step fails. Image Resizer writes to an exclusively created sibling temp file (`CREATE_NEW`), flushes with `FlushFileBuffers`, publishes with non-replacing `FileRenameInfo`, and marks failed or cancelled temp files with `FileDispositionInfo` before closing the handle.
- Exiting the app or pressing the emergency exit shortcut signals background workers to stop, physically hides any Color Picker shields, restores modified taskbars, unpins windows pinned by BloodToys, releases keep-awake state, unregisters hotkeys and hooks, closes folder watchers, and drains workers cleanly.

## Building and running

BloodToys targets Windows 11 x86-64 (`x86_64-pc-windows-msvc`) and requires:

- [Blood `0.0.25`](https://github.com/anomalyco/blood/releases)
- LLVM (`clang.exe` and `lld-link.exe`)
- Visual Studio C++ Build Tools with the Windows 11 SDK

Fetch dependencies, type-check, lint, and build an optimized release executable:

```powershell
blood pkg fetch
blood check --all-errors
blood lint
blood build bloodtoys.app.main --release --opt=3 --lto=thin -o bloodtoys.exe
```

Run tests for pure packages:

```powershell
blood test --engine vm core/taskbar core/zones core/launcher core/utilities
```

Run the app or headless verification commands:

```powershell
.\bloodtoys.exe                      # Safe-test defaults (dry-run taskbar, Ctrl+Alt+Shift+* chords)
.\bloodtoys.exe --live-taskbar       # Apply live taskbar rules on startup
.\bloodtoys.exe --standard-hotkeys   # Use standard PowerToys-style shortcuts
.\bloodtoys.exe --start-hidden       # Start in the background without opening the Hub
.\bloodtoys.exe --peek path\to\file  # Open Peek directly on a file

.\bloodtoys.exe --smoke              # Headless runtime, hotkey, hook, and teardown smoke check
.\bloodtoys.exe --self-test          # Direct3D 12 UI kit and Win32 handle/NTFS self-tests
.\bloodtoys.exe --bench              # Headless Windows startup, polling, probe, and search timings
.\bloodtoys.exe --dump-shots .\shots # Render all 21 UI views to PNG
```

## License

Released under the [MIT License](LICENSE).
