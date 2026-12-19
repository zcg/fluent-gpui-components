# fluent-gpui-components Guide

Pure-Rust Fluent Design (WinUI 3) component library for GPUI.

## Layout

- `lib.rs` — crate init, re-exports, font registration.
- `theme.rs` — theme tokens, `Backdrop`, Windows DWM/accent backdrop application.
- `motion.rs` — animation clock, easing, frame scheduling.
- `icon.rs` / `fonts/` — bundled Fluent System Icons font and sorted `FLUENT_ICONS` table.
- `typography.rs` — type ramp and `fluent_text`.
- `controls/` — one module per control, with unit tests colocated in `mod.rs` or submodules.

## Rules

- Run `cargo fmt --all` and `cargo test -p fluent-gpui-components --lib` after edits.
- Keep `FLUENT_ICONS` strictly sorted by name; lookup uses binary search.
- Focus visuals are keyboard-only and outset by 3px; selection uses a subtle fill plus animated leading pill, never an accent border ring.
- Floating surfaces and overlays must use `.occlude()`.
- Dialog entrance animations keep final layout geometry fixed and animate opacity only; never scale font sizes, layout metrics, or translate individual text blocks.
- Backdrop materials: DWM for Mica/Mica Alt/Acrylic; Win32 accent blur + theme tint for Acrylic Thin.
- `FluentImageStore` must keep visible entries drawable, evict inactive entries first, share parsed SVGs per source, account raster bytes, and release retired images with `drop_image`.
