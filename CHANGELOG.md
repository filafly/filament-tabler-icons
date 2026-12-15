# Changelog

## v1.1.0 - 2026-12-15

- 660 new icons: the `Tabler` enum now has all 6,935 icons from secondnetwork/blade-tabler-icons 3.57 (was 6,275). No icon was renamed or removed, so existing enum cases keep working.
- Requires secondnetwork/blade-tabler-icons ^3.57, the release that ships the new SVGs.
- With `->filled()`, five more of the 228 Filament UI icons switch to a filled version (121, was 116), because Tabler added filled `layout-columns`, `highlight`, `table-column` and `table-row`.

## v1.0.0 - 2026-11-23

- First release: Tabler Icons for every Filament 4 and 5 UI icon alias (222 in Filament 5.12), registered with `TablerIcons::make()`.
- Outline (default) and filled styles: `->filled()`, plus per-alias and per-icon style overrides.
- `Tabler` enum with all 6,275 icons from secondnetwork/blade-tabler-icons 3.x.
