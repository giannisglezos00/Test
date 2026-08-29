# Athens Transit Simulation

A browser-based simulation of Athens public transport — trains animate
along real routes according to real STASY schedule data, on a schematic
map, with a controllable/accelerated clock and a live real-time mode.

Everything lives in one self-contained file: `index.html`. No build
step, no server, no dependencies — just open it.

## Running it

```
open index.html          # or double-click it
```

or serve it statically if you prefer:

```
python3 -m http.server
```

## Current scope

- **Metro**: M1 (Green), M2 (Red), M3 (Blue, including the Airport
  branch) — real station lists, travel times, and summer-2026 frequency
  data from stasy.gr.
- **Tram**: T6 (Syntagma–Pikrodafni) and T7 (Akti Poseidonos–Asklipieio
  Voulas) — same, from stasy.gr.
- **Proastiakos** (suburban rail) and **Hellenic Train** (intercity) are
  not yet included — no real schedule data has been gathered for them
  yet. They're listed in the sidebar as "awaiting data" rather than
  faked.
- Station **map geometry is a placeholder**: real coordinates from the
  project's Figma design haven't been imported yet (pending a map-audit
  fix pass), so each route is drawn as its own straight horizontal lane,
  spaced by real travel time, not real geography.

## How the data is organized (`index.html` → `<script id="data">`)

Three structures, kept separate because they change at different rates:

- `STATIONS` — id → display name. Coordinates are intentionally *not*
  stored here yet (see "Current scope" above) — the app derives an
  on-screen position per (route, stop index) at render time.
- `LINES` — one entry per line, each holding one or more `routes`
  (branches share trunk stations rather than duplicating geometry).
- `SCHEDULES` — per route, either `headway` (frequency bands, with a
  compact date-range **override** table for the real STASY summer-2026
  schedule) or `explicit` (a literal departure list) mode, plus
  `stopTimeOffsets` (real, direction-asymmetric travel times) and a
  `source` block recording where the data came from.

### Adding a new schedule source

When new real data comes in (a pasted timetable, screenshot, or PDF):

1. Find or add the relevant station ids in `STATIONS` and route in
   `LINES` (placeholder-fine if geometry isn't known yet).
2. Add/update its entry in `SCHEDULES`: `stopTimeOffsets` for travel
   times, and either `overrides` (compact `parseOverrides()` text block)
   for headway data or `explicitDepartures` for a literal timetable.
3. Set `dataStatus` (`placeholder` / `partial` / `verified`) and fill in
   `source` (type, url, capturedDate, notes).
4. Add a one-line changelog comment at the top of the `DATA` script
   block noting what changed and why.

Full data provenance and known caveats (a couple of interpolated/
approximated values where source tables were incomplete or
inconsistent) are documented inline in the `SCHEDULES` comments, and in
more detail in `/root/.claude/plans/i-want-to-make-dapper-mitten.md`
from the session that built this.
