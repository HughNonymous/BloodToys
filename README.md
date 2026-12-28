<div align="center">

<img src="assets/bloodtoys-icon.png" alt="BloodToys" width="112">

# BloodToys

PowerToys and TranslucentTB as one native Windows 11 app, written in Blood.

</div>

PowerToys usually sits around a dozen background processes and half a gigabyte of RAM for everyday window tools. TranslucentTB takes another 85 MB on top of that just to clear the taskbar. BloodToys folds the modules you actually use every day into a single Windows 11 executable written in [Blood](https://github.com/anomalyco/blood).

The UI draws directly on Direct3D 12 through Blood's `pkg/ui` with Windows 11 Acrylic backdrops and DirectWrite text. System integration calls Windows DLLs straight from `.blood` with no WebView2, Electron, .NET runtime, or custom C glue in this repo.

> [!NOTE]
> BloodToys is an early work in progress targeting Windows 11 x86-64 on pre-alpha Blood `0.0.25`. Layouts, CLI flags, and config formats will still move around before a first release.

## What it replaces

| Module | Replaces | Scope |
| --- | --- | --- |
| Taskbar | TranslucentTB | Dynamic clear, blur, acrylic, and opaque states across desktop, maximized windows, Start, and Search |
| Window zones | FancyZones | Custom canvas layouts, DWM shadow-border math, 120 Hz drag-snap overlay, and keyboard cycling |
| Command palette | PowerToys Run & Command Palette | Global-hotkey Acrylic launcher with fuzzy search across apps, open windows, files, and calculator |
| Always on Top | AlwaysOnTop | Hotkey pin toggle with a rounded accent border that steps aside in fullscreen games |
| Color Picker | ColorPicker | Pixel magnifier with HEX, RGB, OKLCH, linear sRGB, Display P3, ACEScg, and WCAG contrast |
| Utilities | Peek, Awake, PowerRename, Image Resizer | Quick file preview, keep-awake toggle, regex bulk rename with dry-run, and parallel Lanczos3 resizing |

## Architecture

Everything in this repository is `.blood`. Pure logic such as zone geometry, taskbar state rules, fuzzy ranking, and bulk-rename planning lives in `caps: []` packages with zero OS access, tested through `blood test` and `pkg/verify` model checking.

The Windows layer binds flat system DLLs like `user32`, `dwmapi`, `gdi32`, and `kernel32` through Blood's `extern service` declarations. Any window surface, panel, or overlay renders through `pkg/ui`.

## Safety rules

Utilities that hook the taskbar and window manager should never leave Windows in a broken state.

- BloodToys never alters or disables your existing PowerToys and TranslucentTB installs.
- Nothing touches `HKLM` or registers a Windows startup entry unless you opt in.
- Exiting the app tears down every hotkey and event hook while restoring the taskbar state.
- Input never passes through blocking low-level keyboard hooks.

## Building

BloodToys targets Windows 11 x86-64 (`x86_64-pc-windows-msvc`) and requires:

- [Blood `0.0.25`](https://github.com/anomalyco/blood/releases)
- LLVM (`clang.exe` and `lld-link.exe`)
- Visual Studio C++ Build Tools with the Windows 11 SDK

Build and run steps will live here once the first runnable milestone lands on `main`.

## License

Released under the [MIT License](LICENSE).
