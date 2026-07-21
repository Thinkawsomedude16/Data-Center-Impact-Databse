# Changelog

All notable changes to the Data Center Impact Database.

## 2026-07-19

### Added
- **China focus area** with a map of all eight national computing hubs, split between
  eastern demand centres and western "East Data West Computing" hubs (9 findings).
- Pennsylvania mandatory usage-reporting law (HB 1924), stalled PA bills, Sanders/AOC
  federal companion bills, and New York moratorium carve-outs.

### Changed
- Manual "Run scan now" control disabled and greyed out; the simulated scan routine was
  removed rather than left dormant, since the file has no network layer.

## 2026-07-16

### Added
- **Australia focus area** with map (6 locations, 10 findings), sourced largely from
  AEMO, CSIRO, and the Clean Energy Regulator — including the "phantom demand" finding
  that roughly 6 of every 7 requested megawatts are unlikely to materialise.
- United Kingdom coverage (consumption, capacity, CNI status, water shortfall and the
  reporting gap) and Ireland's finalized CRU connection policy.
- New York moratorium mechanics, local NY moratoria, Sen. Markey's federal draft, and
  University of Cambridge heat-island research.

## 2026-07-15

### Added
- **"Not Completed" archive** — a filterable section of projects cancelled, blocked,
  withdrawn, or stalled, tagged by outcome with confidence flags and a prominent caveat
  about speculative-rezoning cancellations.
- New York's first-in-the-nation statewide moratorium (primary source: Governor's
  office), New Jersey's Fair Share Act, Virginia's energy tax, and the nationwide wave of
  local pauses.

### Changed
- Search bar and geography dropdown now adapt per view: the dropdown appears only where
  it applies, and the search placeholder reflects what is actually being searched.
- Removed the source-area listing from the header meta line.

## 2026-07-14

### Added
- **European Union focus area** with map (8 locations).
- **United States focus area** with map (13 locations).
- Non-US/Europe coverage: Asia-Pacific, MENA, Latin America, Africa, and global equity
  findings from the IEA, UN University, WEF, and regional think tanks.

### Changed
- Michigan map gained county boundaries (all 83), independent layer toggles, and bounded
  zoom and pan.
- Markers and labels counter-scale on zoom so they hold a constant screen size.
- Fixed hover breaking after the first click (pointer capture now deferred until a drag
  actually begins).

## Earlier

- Initial build: category browsing across 13 impact dimensions, search and geography
  filters, sources directory, Michigan focus area with interactive map, and the
  single-file self-contained architecture.
