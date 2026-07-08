---
name: flet-compat
description: Handle Flet legacy(≤0.28) vs current(0.84+) API differences when adding/altering GUI code. Use whenever touching gui/ code or upgrading Flet.
---

# Flet Version Compatibility Shims

This codebase runs on both legacy Flet (≤0.28) and current (0.84+). New GUI code must not break either. Detection idiom: `_FLET_LEGACY = hasattr(ft, "FilePickerResultEvent")` (see `gui/main_window.py`).

## Known shims (reuse, don't reinvent)

| Area | Legacy (≤0.28) | Current (0.84+) | Where handled |
|---|---|---|---|
| FilePicker | `on_result` callback + `page.overlay` | awaitable + `page.services` | `main_window.py` |
| PlotlyChart | `flet.plotly_chart` | `flet_charts.plotly_chart` (separate pkg) | `graph_panel.py` try-import |
| ExpansionTile | `expanded` kwarg | `initially_expanded` | `signal_tree_panel.py` introspects `__init__.__code__.co_varnames` |
| Chart refresh | slot replace OK | must swap a NEW control into `Container.content` (object_patch diff misses slot replacement) | `graph_panel.py` |
| WebView | n/a | NOT supported on Windows desktop — use browser-open fallback | `graph_panel.py` ブラウザで開く |

## Rules for new GUI code

1. Grep for an existing shim before writing one; extend the existing pattern.
2. Feature-detect with `hasattr`/introspection — never version-string compare.
3. Big lists: never feed >~2000 controls to a ListView (Python→Flutter IPC serializes all controls). Use TracePanel-style page-windowed rendering.
4. Threads calling `page.update()`: throttle (≥0.3s) and wrap in `try/except RuntimeError`.
5. In-app charts: matplotlib SVG preview (kaleido hangs on Py 3.13+); full interactivity via browser-open HTML.
6. After changes, manually verify on the installed Flet version (`pip show flet`) and note any new shim in CLAUDE.md's quirks table.
