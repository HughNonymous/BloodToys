<div align="center">

<img src="assets/bloodtoys-icon.png" alt="BloodToys" width="112">

# BloodToys

PowerToys and TranslucentTB as one native Windows 11 app, written in Blood.

</div>

PowerToys usually runs around a dozen background processes and half a gigabyte of RAM for everyday desktop tools. TranslucentTB adds another 85 MB on top of that just to clear the taskbar. BloodToys folds the modules you use every day into a single Windows 11 executable written in [Blood](https://github.com/anomalyco/blood), sitting around 11 MB of working-set memory in local smoke runs.

The UI draws directly on Direct3D 12 and DirectWrite through Blood's `pkg/ui`. Floating panels fall back to opaque OLED dark fills on Windows while `pkg/ui` does not yet expose native Acrylic backdrops on Win32. System integration calls Windows DLLs straight from `.blood` with no WebView2, Electron, .NET runtime, or custom C glue in this repo.

> [!NOTE]
> BloodToys targets Windows 11 x86-64 on pre-alpha Blood `0.0.25`. Layouts, CLI flags, and config keys may still change before a tagged release.

## Screenshots

Rendered on Windows 11 with Direct3D 12 and DirectWrite.

| Control Hub | Command Palette |
| --- | --- |
| ![Control Hub overview](docs/screenshots/hub-overview.png) | ![Command Palette fuzzy search](docs/screenshots/command-palette.png) |

| Window Zones Editor | Color Picker |
| --- | --- |
| ![Window Zones Editor](docs/screenshots/zone-editor.png) | ![Color Picker inspector](docs/screenshots/color-inspector.png) |

| Peek | PowerRename |
| --- | --- |
| ![Peek FLAC waveform](docs/screenshots/peek-flac.png) | ![PowerRename live preview](docs/screenshots/power-rename.png) |

## What it replaces

| Module | Replaces | Scope |
| --- | --- | --- |
| Taskbar | TranslucentTB | Dynamic clear, blur, acrylic, and opaque states across desktop, maximized windows, Start, Search, battery saver, and fullscreen, with read-only TranslucentTB config import |
| Window zones | FancyZones | Canvas and grid layouts, DWM extended-frame shadow math, drag-snap overlay with Ctrl-to-span, keyboard zone cycling, interactive editor, and read-only FancyZones layout import |
| Command palette | PowerToys Run & Command Palette | Global-hotkey launcher with Smith-Waterman fuzzy search across Start Menu apps, open windows, Steam games, files, commands, and an exact calculator |
| Always on Top | AlwaysOnTop | Global hotkey pin toggle with a rounded accent border that steps aside for fullscreen windows |
| Color Picker | ColorPicker | Per-monitor click-capturing pixel loupe with HEX, RGB, HSL, OKLCH, linear sRGB, Display P3, ACEScg, shade strip, and WCAG 2.1 contrast |
| Utilities | Peek, Awake, PowerRename, Image Resizer | Quick preview for images, SVG, Markdown, syntax-highlighted code, and streaming FLAC audio; keep-awake timer; regex bulk rename with handle-verified NTFS moves and rollback; Lanczos3 image resizing |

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
- PowerRename checks NTFS file identities on open handles before renaming with non-replacing `FileRenameInfo`, and reverses completed moves if a step fails. Image Resizer writes with `CREATE_NEW` and marks failed outputs with `FileDispositionInfo` before closing the handle.
- Exiting the app or pressing the emergency exit shortcut restores modified taskbars, unpins windows pinned by BloodToys, releases keep-awake state, and unregisters hotkeys and hooks.

## Building and running

BloodToys targets Windows 11 x86-64 (`x86_64-pc-windows-msvc`) and requires:

- [Blood `0.0.25`](https://github.com/anomalyco/blood/releases)
- LLVM (`clang.exe` and `lld-link.exe`)
- Visual Studio C++ Build Tools with the Windows 11 SDK

Fetch dependencies, type-check, lint, and build:

```powershell
blood pkg fetch
blood check --all-errors
blood lint
blood build bloodtoys.app.main -o bloodtoys.exe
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
.\bloodtoys.exe --dump-shots .\shots # Render all 15 UI views to PNG
```

## License

Released under the [MIT License](LICENSE).
