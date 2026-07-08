---
name: add-asc-variant
description: Add or fix support for an ASC log format variant (new CANoe output, frame type, or field). Covers the multi-file ripple — parser, model, writer, index cache, tests. Use for any ASC parsing change.
---

# Add an ASC Format Variant

ASC parsing changes ripple through five places. Missing one causes silent data corruption (esp. stale index caches).

## Checklist

1. **`src/can_parser/asc_parser.py`** — extend/adjust the Classic CAN or CAN FD regex. Vector CANoe 17.x field widths vary; keep `\s*` tolerance. Extended IDs carry a trailing `x`. Test against a real log excerpt.
2. **`src/models/can_frame.py`** — if a new field is needed: add to `CanFrame` (`@dataclass(slots=True)` — keep slots!), update `DLC_TO_LENGTH` if DLC semantics change, and derived properties (`id_hex`, `type_str`, ...).
3. **`src/can_parser/asc_writer.py`** — `format_frame_as_asc` must round-trip the new variant (used by realtime logging). Note `export_filtered` re-streams source lines and is unaffected by frame-shape changes, but its line filter may need the new pattern.
4. **`src/can_parser/asc_index.py`** — **bump `INDEX_SCHEMA_VERSION`** whenever `CanFrame` or `AscHeader` shape changes. Stale gzip+pickle caches otherwise load as the wrong dataclass shape.
5. **`tests/`** — add a test with an inline sample of the new format (existing style: embed ASC text, write temp file, parse, assert, `unlink(missing_ok=True)` in finally; `sys.path.insert(0, .../src)` at top). Run `pytest tests/`.

## Also

- Update `docs/SPEC_CAN_Tool.md` §6.2 (ASC format reference) and `TASKS.md` — see the `sync-spec-tasks` skill.
- If the variant affects decoding, check `DbcLoader.decode_frame` multiplexed-signal filtering still holds.
