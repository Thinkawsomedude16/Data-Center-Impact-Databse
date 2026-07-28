# Changelog

All notable changes to the Data Center Impact Database.

## 2026-07-27

### Added
- Ratepayer-cost findings tied to the Power Analysis tab: UCS's $4.3B in socialized PJM
  connection costs (2024), Monitoring Analytics attributing 63% of the PJM capacity-price
  spike to data centers, Loudoun County ("Data Center Alley") voting to explore a
  moratorium, and New Hampshire's deregulatory off-grid law as a counter-current.


## 2026-07-21

### Added
- **Power Analysis section** — a companion to Water Analysis built around PUE: an efficiency
  spectrum (hyperscale ~1.10 to legacy ~2.0), the Uptime Institute plateau chart showing PUE
  flat near 1.56 since 2018, a facility calculator (PUE × IT load → facility MW, annual TWh,
  and CO2 by selectable grid source), the grid mix and carbon panel, the "phantom demand"
  interconnection gap, and the national trajectory. Framed against water: power is the
  systemic, national-scale strain. Sourced to DOE/LBNL, Uptime Institute, Ember, EIA, and CRS.


## 2026-07-21

### Changed
- **Mobile formatting** — added responsive rules for phone-width screens (stacked controls,
  reflowed WUE spectrum rows, two-up stat blocks, narrower map popups, wrapping header).
  All rules are media-query-scoped so the desktop layout (≥781px) is unchanged.


## 2026-07-21

### Added
- **Water Analysis section** — an interactive analysis of US data-center water use built
  around Water Usage Effectiveness (WUE): a cooling-method spectrum spanning air-cooled to
  arid-peak evaporative, a facility calculator (cooling type × IT load → estimated gal/day),
  the direct-vs-indirect split, Microsoft's year-over-year WUE trend, and national scale in
  context. Sourced to Berkeley Lab, ITIF, EESI, corporate sustainability reports, and a
  peer-reviewed arXiv method paper.

## 2026-07-21 (earlier)

### Added
- State moratorium-**bill** landscape (distinct from enacted actions): ~12 states with
  filed bills (Georgia, Vermont, Oklahoma, Maryland, and others), most stalled; Maine's
  contested veto-then-law status; Vermont's S.205 as the longest proposed pause; and
  South Dakota's SB 135 protecting local control.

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
