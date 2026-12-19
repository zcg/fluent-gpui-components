# fluent-gpui-components

Pure-Rust [Fluent Design](https://learn.microsoft.com/windows/apps/design/) (WinUI 3) components for [GPUI](https://gpui.rs), plus an interactive gallery.

## Crates

| Path | Package | Role |
| --- | --- | --- |
| `src/fluent-gpui-components` | `fluent-gpui-components` | Component library |
| `src/fluent-gpui-gallery` | `fluent-gpui-gallery` | Gallery application |

`fluent-gpui-components` covers buttons and toggles, text input, status and progress, layout, navigation, menus and dialogs, collections, date and time, media, and a window title bar. Theme (light, dark, and Windows backdrop materials), the type ramp, and per-frame motion live beside the controls.

## Build

Rust 1.85 or newer (edition 2024). The gallery uses the bundled Fluent System Icons font; UI text uses Segoe UI Variable when available.

GPUI is consumed from the `gpui-fast` git dependency pinned in `Cargo.lock`.

```powershell
cargo check --workspace
cargo test --workspace
cargo run -p fluent-gpui-gallery
```

## License

0BSD — Copyright (C) 2026 zcg.
