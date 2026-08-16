# Changelog

All notable changes to the Data Center Impact Database.

## 2026-08-16 (Illinois POWER Act scan)

### Added
- Illinois: the comprehensive POWER Act (SB4016/HB5513) — hyperscale water-permit, community-
  benefit, and ratepayer-protection rules — failed to advance before the General Assembly
  adjourned June 1, 2026, even as Gov. Pritzker separately suspended state data-center tax
  incentives for two years (effective July 1, 2026). Documents the "guardrail bill that didn't
  pass" side of the policy landscape.


## 2026-08-08 (Correction: Saline tax deal)

### Corrected
- Fixed a material error in the flagship Michigan tax case. Grounding the Saline Township
  "Barn" claim in primary/close-to-primary sources (township documents via Bridge Michigan,
  WEMU, Crain's) revealed the July 14 vote to cap the abatement at $4.81B was REVERSED 5-0 on
  July 17: the board granted the full 12-year, 50% break on the ~$43B valuation, as required by
  a 2025 Washtenaw County Circuit Court consent judgment. Record 483 and the Tax & Economics
  panel now reflect ~$147M/yr forgone (~$105M education, ~$27M county, ~$15M township/other),
  replacing the earlier capped-deal figures ($26M/$10M/$4M). Clawback provision noted.


## 2026-08-08 (Texas & Oregon scan)

### Added
- Texas: Gov. Abbott's Aug. 3 directive pausing new data-center grid connections pending an
  ERCOT/PUC audit (~474 GW queued, ~90% data centers) — a major action in the largest US market.
- Oregon: proposed three-year statewide moratorium for the 2027 session; Gov. Kotek's advisers
  decline the word "moratorium."


## 2026-08-06 (Correlate moratoria onto Michigan map)

### Changed
- The Michigan Studies map now draws its moratoria from the national Moratorium Nation dataset
  (one source of truth): 57 verified MI instruments (was ~35 hand-built), colored by status
  (in force / pending / expired), with a status legend. Added county-choropleth shading for
  the 2 Michigan counties under a county-wide moratorium (Delta, Huron), matching the national
  moratoria map's county-only logic. Removed the now-redundant michiganMoratoria array.


## 2026-08-06 (Scroll to top on tab switch)

### Changed
- Switching views/tabs now jumps back to the top of the page, instead of retaining the
  previous scroll position. Searching and filtering within a view keep your position.


## 2026-08-06 (Property tax & economics)

### Added
- Five findings (480-484) on data-center property tax: the pro-contribution case (Virginia
  ~$1.3B, Loudoun 38% of general fund, ~$5,856/yr homeowner benefit), the abatement-cost
  critique (Good Jobs First — GA $2.5B loss, $9B five-year), subsidy-per-job ($1.95M avg),
  and Michigan specifics (Saline "Barn" deal, tax-break repeal push).
- New "Tax & Economics" analysis view with both-sides framing, a prominent "depends on the
  deal" caveat, and a Michigan Saline Township breakdown ($26M schools / $10M township /
  $4M library per year).


## 2026-08-04 (Fix popup self-flicker loop)

### Fixed
- Fixed the flicker loop where a hover popup appearing under the cursor would trigger the
  marker's mouseleave (hiding it), then re-enter (showing it), repeating. Hover popups and
  list cards are now pointer-events:none, so the cursor passes through to the marker beneath
  and the popup can't steal hover. Clicking to pin restores interactivity (links clickable)
  via a .pinned class. Applied to all six maps and the moratoria list cards.


## 2026-08-04 (Uniform hand cursor + hover debounce)

### Changed / Fixed
- Switched all six maps from crosshair to a uniform hand (pointer) cursor over the whole map
  surface — signals clickability without the hand-vs-arrow flicker (grabbing while panning).
- Added a 90ms debounce to popup/list-card hide: brief marker-edge crossings no longer strobe
  the info box, and re-entering within the window keeps it stable. Pinned popups unaffected.


## 2026-08-04 (Cursor fix across all maps)

### Fixed
- Applied the stable-crosshair cursor fix to all remaining maps (US, EU, Australia, China,
  Michigan), matching the moratoria map: consistent crosshair over the map surface, grabbing
  hand while panning, no hand-vs-arrow flicker. Hover and click unchanged.


## 2026-08-04 (Cursor flicker fix)

### Fixed
- Eliminated the hand-vs-arrow cursor flicker on the dense moratoria map. The cursor now
  stays a consistent crosshair over the entire map surface (markers, gaps, and counties
  alike), switching only to a grabbing hand while panning. Because there is no longer a
  pointer region to flip in and out of, the flicker cannot occur regardless of marker
  density. Hover and click behavior unchanged.


## 2026-08-04 (Marker hover flicker fix)

### Fixed
- Moratoria markers no longer flicker the cursor between hand and arrow on hover. The large
  r=11 halo was catching pointer events, so adjacent markers' hit areas overlapped heavily.
  Halo and dot are now visual-only (pointer-events: none); a single transparent r=6.5 hit
  circle is the target — halving hit-area overlap (3,540 → 1,719 pairs) while staying easy to
  click. Marker visual size is unchanged.


## 2026-08-04 (Spiderfy overlapping markers)

### Changed
- Moratoria-map markers sharing (nearly) the same projected point are now fanned out in a
  small circle around their shared location, so each is individually hoverable/clickable.
  33 clusters affected — e.g. Oliver County ND Phases 1-3 and city/county pairs that
  previously stacked into an unreachable single dot. All 505 markers now have distinct positions.


## 2026-08-04 (Deeper moratoria zoom)

### Changed
- Raised the moratoria map's maximum zoom from ~6.7x to ~20x, so dense marker clusters and
  individual counties can be resolved. Markers stay constant-size via counter-scaling.


## 2026-08-04 (Full moratorium descriptions)

### Changed
- Map-marker popups and list-entry cards on the moratoria view now show the FULL description
  text (previously truncated at 90 chars for 180 of 505 entries). Long descriptions scroll
  within the popup/card rather than overflow. Added ~18KB.


## 2026-08-04 (County-wide shading only)

### Changed
- The moratoria choropleth now shades a county ONLY when a county-wide moratorium instrument
  covers it (205 county-type instruments → 203 counties), instead of any county containing a
  city/township pause (was 380). Recomputed via point-in-polygon on county-type instruments
  only; toggle and legend relabeled "County-wide" to make the distinction explicit.


## 2026-08-04 (Federal Ratepayer Protection Act)

### Added
- Federal Ratepayer Protection Act (H.R. 9340) — bipartisan 52-0 House Energy & Commerce
  committee vote; PURPA 111(d) large-load cost-recovery standard for data centers. Added as
  the "make them pay their own way" counterpart to the Sanders/AOC moratorium bill, which was
  enriched with its confirmed bill number (S.4214/H.R.9442) and coalition backing.


## 2026-08-01 (Industry comparisons)

### Added
- Four findings (475–478) comparing data-center water and electricity use to other sectors:
  vs. all US water withdrawals (<0.05%), the golf-course comparison, why cross-sector water
  comparisons mislead (peer-reviewed), and power vs. industry incl. the AI-vs-aluminum squeeze.
- Visual comparison panels in both the Water and Power Analysis tabs — sector bar charts with
  a prominent "these comparisons can mislead" caveat callout (withdrawal-vs-consumption, water
  types, local concentration for water; model-dependent projections for power).


## 2026-08-01 (County choropleth layer)

### Added
- A US county layer for the moratoria map: all 3,107 contiguous-US counties (sourced from
  Census/Plotly FIPS GeoJSON, projected to the existing US map and simplified), with the 380
  counties containing at least one moratorium shaded by status (in force / pending / past)
  via a point-in-polygon join of the 505 instruments. Toggleable on/off. This turns the
  dense marker cloud into a readable geographic pattern. Added ~350KB to the single file.


## 2026-08-01 (Moratorium tracker refresh)

### Changed
- Refreshed the US Moratoria Map from the updated Moratorium Nation dataset: 201 → 505
  geocoded data-center instruments (421 now in force), spanning 42 states and running
  through July 2026. Michigan (57) has overtaken Ohio (52) as the state with the most local
  moratoria. Banner, list, and the summary finding updated to match.


## 2026-07-30 (Lansing moratorium)

### Added
- Lansing, MI 182-day data-center moratorium (City Council 7-1, July 13; effective July 27
  through Jan 25, 2027), following the April withdrawal of Deep Green's downtown proposal
  after resident opposition. Relevant to the Michigan focus area.


## 2026-07-30 (Remove refresh panel)

### Removed
- The "Automated source refresh" panel (schedule toggle, disabled Run-scan button, and
  simulated log) — it only ever simulated a scan since the app has no network layer. Real
  scans are run externally and baked into the data, so the panel was misleading. Its CSS
  and scheduler JS were removed too.


## 2026-07-30 (Moratoria list click-to-pin)

### Added
- List rows can now be click/tapped to pin their detail card open; click the same row to
  unpin, another row to switch, or anywhere else to dismiss. Makes the detail cards usable
  on touch devices, not just hover.


## 2026-07-30 (Moratoria list hover cards)

### Added
- Hovering a row in the moratoria list now shows a styled detail card (status, jurisdiction,
  type, full state name, enacted date, and the complete duration text) — matching the map
  popups, replacing the plain browser tooltip.


## 2026-07-30 (Denser moratoria list)

### Changed
- Compressed the moratoria list to roughly half its height: single-line rows (jurisdiction
  + enacted date), jurisdiction type moved to a hover tooltip, narrower state columns, and
  tighter spacing. Crypto overlap shown as a compact asterisk.


## 2026-07-30 (Collapsible moratoria list)

### Changed
- The moratoria status list is now collapsible — click any status header (or Enter/Space
  when focused) to expand/collapse that group. Collapse state persists across filter changes.


## 2026-07-30 (Moratoria list)

### Added
- Categorized text list beneath the moratoria map — all 201 instruments grouped by the same
  three statuses (in force / pending / expired-replaced), then by state, each showing
  jurisdiction, type, date, and crypto overlap. Respects the active status filter.


## 2026-07-30 (US Moratoria Map)

### Added
- **US Moratoria Map** — a new interactive focus-area map plotting all 201 geocoded local
  data-center moratorium instruments from the Moratorium Nation open dataset (CC-BY-4.0),
  color-coded by status (in force / pending / expired-replaced), with a status filter,
  per-instrument popups (jurisdiction, type, date, duration, crypto overlap), and the
  Rockefeller Institute megawatt-threshold breakdown for state-level bills. Reuses the
  existing US map geometry and the shared zoom/pan/hover pattern.


## 2026-07-30 (moratorium sourcing)

### Added
- "Moratorium Nation" (Bommarito, SSRN working paper + 222-instrument open dataset,
  CC-BY-4.0) added as an authoritative aggregate source for the local-pause wave — far more
  rigorous than the crowd-maintained trackers, with triple-checked coordinates and state
  rankings (Ohio 35, Michigan 34, Georgia 24). Also added the Rockefeller Institute's
  megawatt-threshold breakdown showing moratorium coverage varies 100-fold (1 MW to 100 MW).


## 2026-07-30

### Added / Changed
- Oklahoma SB 1488 (100 MW moratorium to Nov 2029) added; Michigan record updated with the
  Senate companion bills (SB 1018-1020), the June 2026 renewed push, and Gov. Whitmer's
  explicit veto stance — re-sourced to the Michigan Legislature primary bill text.


## 2026-07-27 (Power Analysis accuracy fixes)

### Changed
- **Power calculator corrected after the same audit applied to water:** (1) added an
  average-utilization slider — annual energy and CO2 previously assumed 100% continuous
  load, inconsistent with the ~50% factor used for the national GW figure beside it;
  (2) added a note that the simplified 4-bucket grid mix multiplies out to ~346 g vs the
  authoritative 384 g measured average (Ember), because it omits petroleum/other and treats
  clean sources as zero; (3) flagged that renewable/nuclear are shown at operational 0 g
  while lifecycle emissions are ~12–48 g/kWh.


## 2026-07-27 (Water Analysis accuracy fixes)

### Changed
- **Water calculator corrected after a sourcing audit:** (1) added an average-utilization
  slider — the estimate previously assumed 100% continuous load (an upper bound) without
  saying so; (2) relabeled the "1.8 L/kWh industry average" as a *typical evaporatively-
  cooled* figure (Shehabi 2016) and added the true current US fleet-weighted average of
  ~0.38–0.48 (2024 LBNL); (3) clarified that the 12× indirect:direct ratio is a national
  aggregate, while a single facility is ~3–4× (Virginia Tech / Marston).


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
