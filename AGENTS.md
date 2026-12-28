# Contributor and agent guide

## Language and structure

- Write all application code and tests in `.blood`. Do not add other programming languages or web frontends to this repository.
- Render UI through Blood's `pkg/ui` (native Direct3D 12 and DirectWrite on Windows) plus `pkg/ui/desktop`. Bind Win32 APIs directly in `.blood` via `extern service`, with no WebView2 or Electron.
- Keep pure logic in `caps: []` packages separate from Win32 FFI. Verify state machines like zone geometry and taskbar transitions with `blood test` and `pkg/verify` before hooking up live OS calls.
- Run `blood check` and `blood lint` against Blood's conventions from `blood guide`.

## Windows safety

- Leave existing PowerToys and TranslucentTB installs alone. Read their configs only when importing layouts or preferences.
- Never write to `HKLM` or Windows startup keys without explicit opt-in.
- Avoid blocking `WH_KEYBOARD_LL` hooks that can stall desktop input. Use `RegisterHotKey` and non-blocking `SetWinEventHook` listeners with guaranteed teardown.
- Restore `Shell_TrayWnd` taskbar state and unregister all hotkeys and hooks whenever the app exits.
- Keep headless smoke tests and non-colliding test hotkeys working so development stays safe on an active desktop.

## Repo and commit standards

- Write imperative commit subjects of 50 characters or fewer and explain why in the body when the diff needs context. Keep `main` free of noisy WIP commits.
- Never commit build outputs, downloaded SDKs, caches, or local machine paths.
- Keep docs and UI copy direct and honest.
