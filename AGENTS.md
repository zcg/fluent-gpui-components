# Fluent GPUI Workspace Guide

This workspace hosts the pure-Rust GPUI Fluent Design (WinUI 3) component library (`fluent-gpui-components`) and its interactive showcase (`fluent-gpui-gallery`).

## Common Commands

```powershell
cargo check --workspace
cargo test --workspace
cargo test -p fluent-gpui-components --lib
cargo build -p fluent-gpui-gallery
cargo run -p fluent-gpui-gallery
cargo fmt --all
```

## Formatting

Rust Style Guide defaults pinned in `rustfmt.toml`: `max_width = 100`, `newline_style = "Unix"`, 4 spaces, edition 2024. Run `cargo fmt --all` after editing `.rs` files.

## Agent Workflow

After code changes, rebuild and relaunch the gallery:

1. `Stop-Process -Name fluent-gpui-gallery -Force -ErrorAction SilentlyContinue`
2. `cargo build -p fluent-gpui-gallery`
3. `Start-Process -FilePath "target\debug\fluent-gpui-gallery.exe"`

## Focus Visual Rules

- Never draw focus rectangles on pointer click. Track a separate `keyboard_focus: bool`, clear it on mouse down/up, set it only on keyboard navigation, and render the focus visual only when `focus.is_focused(window) && keyboard_focus`.
- GPUI borders stroke inward. Outset focus overlays by 3px so they sit around the item and never cover inner chrome or the 3px selection pill.

## Selection Visual Rules

- List/card rows communicate selection with a subtle surface fill and the animated 3px leading accent pill, never a full accent border ring.
- Drive the pill with `ListItemState::pill_progress` / `pill_height` and `pill_opacity`; deselected rows fade out without collapsing the height until the fade finishes.

## Popup Hit-Testing Rules

- Call `.occlude()` on every deferred popup, flyout, menu, teaching tip, dialog layer, and overlay pane that covers sibling content.
- Gate window-level mouse listeners on `hitbox.is_hovered(window)`.

## Icons and Fonts

Fluent System Icons TTFs are bundled under `src/fluent-gpui-components/fonts/` and registered in `fluent_gpui_components::init`. `FLUENT_ICONS` in `icon.rs` is the complete Regular 20px table plus PascalCase aliases; keep it sorted because lookup binary-searches by name.

## Backdrops

- Mica, Mica Alt, and Acrylic use Windows 11 DWM `DWMWA_SYSTEMBACKDROP_TYPE` and `DWMWA_USE_HOSTBACKDROPBRUSH`.
- Acrylic Thin approximates the thin acrylic look with Win32 accent blur (`SetWindowCompositionAttribute`, state 4) plus theme-aware tint; it keeps DWM backdrop attributes active and refreshes the tint when light/dark mode changes.
- On systems below build 22621 or in high contrast, backdrops clamp to None.

## Image Cache

`FluentImageStore` downsamples decodes to display size, tracks active views so visible images stay drawable, retires unused entries under a 32 MiB soft budget and 30 s idle window, and releases retired images from GPUI's sprite atlas via `drop_image`. SVG documents are parsed once per source and raster caches are accounted and retired.
