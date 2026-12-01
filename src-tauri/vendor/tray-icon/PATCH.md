# Local Windows notification protocol fix

Source: `tray-icon` 0.25.1 from crates.io, checksum
`b2b9c52859a94554803ccd4a24b98f74148ebc73b90676d783f3490b1bff9d72`.
The original MIT and Apache-2.0 license files are included.

Only the Windows backend is changed. It registers each icon with
`NOTIFYICON_VERSION_4` and requests `NIF_SHOWTIP` only for nonempty tooltips.
Because `NIM_ADD` always runs under legacy version 0 (where standard tooltips
are enabled by default), registration preserves `uFlags` on `NIM_SETVERSION`
and immediately follows with a version-4 `NIM_MODIFY` so Windows 11's
`SystemTray` commits the absence (or presence) of `NIF_SHOWTIP` even when the
app never calls `set_icon` or `set_tooltip` after startup. When `tooltip` is
omitted, `attrs.title` may supply a nonempty accessible `szTip` label (without
`NIF_SHOWTIP`) so Windows 11 suppresses the empty native tooltip box while
keeping a valid accessible name and `NIN_POPUPOPEN` slot.

Version 4 packs the icon ID into the high word of the callback parameter and
uses `NIN_SELECT` / `NIN_KEYSELECT` for activation and `WM_CONTEXTMENU` for menus.
The callback adapter preserves the existing public events without emitting
duplicate button-up events. Explorer restart re-registration repeats version
negotiation and the post-version modify sync. If negotiation fails, callbacks
retain the legacy interpretation.

`notification.rs` accepts a fake Shell function so the app's unit tests exercise
the actual registration and callback implementation on Linux, macOS and Windows.
It also hosts `HoverTracker`, which fixes upstream `tray-icon` 0.25.1 Windows
hover/leave state bugs that became critical without `NIF_SHOWTIP`:
- Initial `Enter` now records `last_position` and arms the leave-poll timer,
  and `WM_TIMER` keeps `last_position` intact while the cursor remains inside
  the icon rect (instead of clearing it on the first 15ms tick).
- Unavailable tray rects (e.g. closed Windows 11 overflow flyouts) emit
  `Leave` and kill the timer instead of leaving `entered = true` stuck.
- Version-4 `NIN_POPUPOPEN` / `NIN_POPUPCLOSE` notifications synchronize hover
  state with cursor position and reset hover state when hiding the icon.

The remaining platform backends and public API are unchanged.

References:
- https://learn.microsoft.com/en-us/windows/win32/api/shellapi/ns-shellapi-notifyicondataw
- https://learn.microsoft.com/en-us/windows/win32/api/shellapi/nf-shellapi-shell_notifyiconw

Remove this patch when an upstream tray-icon release provides equivalent
tooltip suppression, callback handling, and hover tracking; update Cargo.lock at the same time.
