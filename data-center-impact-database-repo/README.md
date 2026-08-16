# Data Center Impact Database

An interactive, single-file database tracking the documented impacts of data centers
worldwide — electricity, water, health, pollution, economics, grid strain, regulation,
and community response.

**[→ View the live database](https://YOUR-USERNAME.github.io/data-center-impact-database/)**
*(update this link after enabling GitHub Pages — see [Deploying](#deploying) below)*

---

## What this is

A research reference built from **160 sourced findings** drawn from **132 distinct
sources**. Every finding names its source, labels the source type, and links to the
original.

The whole thing is one self-contained HTML file. No build step, no dependencies, no
server, no tracking, and no network calls — open it in a browser and it works, including
offline.

**Last updated:** 2026-07-19

## Coverage

| Focus area | Mapped locations | What it covers |
|---|---|---|
| **United States** | 13 | Major hubs, notable projects, state policy (incl. New York's first statewide moratorium) |
| **European Union** | 8 | EU institutions, the Energy Efficiency Directive, national policy, Ireland's grid bottleneck |
| **China** | 8 | All eight national computing hubs and the "East Data West Computing" strategy |
| **Australia** | 6 | Hubs, the federal Expectations framework, AEMO "phantom demand" |
| **Michigan** | 4 + 35 | Deepest state-level detail: projects, 35 moratorium communities, county boundaries |

Additional findings cover Asia-Pacific, the Middle East and North Africa, Latin America,
Africa, the UK, and global aggregates.

## Features

- **Category browsing** across 13 impact dimensions, with full-text search and a
  geography filter
- **Five interactive maps**, each with zoom, pan, and hover/click detail cards that link
  straight to sources
- **Independent map layers** — on the Michigan map, toggle projects, moratorium
  communities, and county boundaries separately
- **Sources directory** listing every cited source grouped by type
- **US Moratoria Map** with a county choropleth — shades all 380 counties that contain at
  least one moratorium (by point-in-polygon join), toggleable, beneath the instrument markers
 — an interactive map of 201 geocoded local data-center moratoria
  (in force / pending / expired) from the Moratorium Nation open dataset, with a status
  filter and the Rockefeller Institute megawatt-threshold breakdown for state bills
- **Tax & Economics** — property-tax contribution vs. abatement, both framings (pro-industry
  Virginia revenue case and the abatement-cost critique), subsidy-per-job data, and the
  Michigan Saline Township "Barn" deal breakdown
- **Power Analysis** — PUE efficiency spectrum and the post-2018 plateau, a facility
  power/CO2 calculator with selectable grid mix, the phantom-demand gap, and the national
  demand trajectory (176 TWh / 4.4% → 325–580 TWh / 6.7–12% by 2028)
- **Water Analysis** — an interactive breakdown of US data-center water use by cooling
  method (WUE spectrum), a facility calculator, direct-vs-indirect water, the efficiency
  trend over time, and national scale in context
- **"Not Completed" archive** — 9 projects that were cancelled, blocked, withdrawn, or
  stalled, tagged by outcome so a court-voided rezoning reads differently from a quiet
  developer withdrawal

## Sourcing standards

Findings come from government agencies, national laboratories, regulators, grid
operators, universities, peer-reviewed journals, and think tanks. Regional journalism and
trackers are included where they are the only available record — always labeled as such,
never presented as primary sourcing. **Wikipedia is excluded by design.**

Where sources disagree, the database presents the range rather than picking a number.
China's projected 2030 demand, for example, appears as 277–500 TWh because that spread
reflects genuine uncertainty.

## Known limitations

Stated plainly, because a research tool that hides its weak spots is worse than useless:

- **Map geometry is simplified.** Outlines and county borders are recognizable and
  correctly proportioned, but smoother than survey-accurate at maximum zoom.
- **Policy markers sit at representative points.** A statewide or national policy is
  anchored at the capital, not at a specific facility.
- **Aggregate counts exceed mapped items.** Reporting cites 50+ Michigan communities with
  moratoria; 35 are individually verified with coordinates here. That gap is real and
  unresolved in public sources.
- **Some entries are single-source** and flagged accordingly in the interface.
- **The "not completed" archive leans on journalism and trackers**, because operators
  announce launches loudly and abandonments quietly. Many headline "cancellations" were
  early-stage speculative rezonings, not capitalized builds — the archive says so up
  front.
- **Regional sourcing quality varies.** Australia rests largely on AEMO and CSIRO
  directly; China relies more on Western analysis of Chinese policy than on Chinese
  primary sources.

## Deploying

The repository is ready for GitHub Pages:

1. Push to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, select your branch and the **`/docs`** folder.
4. Save. Your site publishes at `https://YOUR-USERNAME.github.io/REPO-NAME/`.
5. Update the link at the top of this README.

`index.html` at the repo root and `docs/index.html` are identical copies — the root one
so people can download a single file, the `docs` one so Pages can serve it.

## Local use

No installation needed. Clone or download, then open `index.html` in any modern browser.
You can also email the file, put it on a shared drive, or run it from a USB stick.

## Privacy and dependencies

The file makes **no API calls and no programmatic network requests** — no `fetch`, no
`XMLHttpRequest`, no external scripts or stylesheets, no analytics, no cookies, no
local storage.

Two things touch the network, neither of them automatic data collection: small favicon
images in the Sources directory load from Google's public favicon service (sending only
the already-public domain name of a cited source), and source links open in a new tab
when you click them. Offline, favicons degrade gracefully to lettered tiles and
everything else works normally.

## Updating the data

All content lives in a `DC_DATA` object inside the single HTML file, alongside the
projected map geometry. To add a finding, add an object to the `records` array with
`category`, `topic`, `finding`, `geography`, `year`, `source`, `sourceType`, and `url`,
then add a matching entry to `SOURCE_TITLES`.

The interface includes a scan scheduler panel, but it is display-only and its manual
button is deliberately disabled: the file has no network layer, so scans are performed
externally and their results written into the dataset.

## License

Code is released under the [MIT License](LICENSE).

The findings summarize and cite third-party sources; each remains the property of its
publisher. Summaries here are written in original wording with attribution and links, and
are intended as research reference under fair use. If you reuse this material, keep the
citations intact and follow the original publishers' terms.
