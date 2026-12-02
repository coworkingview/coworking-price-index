---
license: cc-by-4.0
pretty_name: Coworking Price Index
language:
  - en
tags:
  - coworking
  - flexible-office
  - real-estate
  - prices
  - europe
size_categories:
  - n<1K
---

# Coworking Price Index

Monthly hot-desk prices for coworking spaces in European cities,
taken from the prices the operators themselves publish. Maintained by
[CoworkingView](https://coworkingview.com/en/tools/price-index), an
independent platform to compare coworking spaces and flexible offices.

## November 2026 Snapshot

The vetted November 2026 tables (23–24 November 2026) are in [`november-2026/`](november-2026/):

- **7-city desk medians (EUR/month):** Valencia €220 (9 buildings) · [Barcelona](https://coworkingview.com/es/tools/price-index/barcelona) €232 (33) · [Málaga](https://coworkingview.com/en/tools/price-index/malaga) €250 (10) · [Madrid](https://coworkingview.com/es/tools/price-index/madrid) €284 (32) · [Berlin](https://coworkingview.com/de/tools/price-index/berlin) €300 (88) · [Hamburg](https://coworkingview.com/de/tools/price-index/hamburg) €449 (17) · [Munich](https://coworkingview.com/de/tools/price-index/munich) €499 (12).
- **District breakdowns:** [Berlin](november-2026/berlin-coworking-districts-nov-2026.csv), [Hamburg](november-2026/hamburg-coworking-bezirke-nov-2026.csv), [Munich](november-2026/muenchen-coworking-bezirke-nov-2026.csv), [Madrid](november-2026/madrid-coworking-distritos-nov-2026.csv), and [Barcelona](november-2026/barcelona-coworking-distritos-nov-2026.csv).

## Files

| File | One row per | Main columns |
|---|---|---|
| `price-index-cities.csv` | city | `median_per_desk_month`, `buildings_priced`, `source_url`. The October columns (`p25`, `p75`, `min`, `max`, `price_points`, `buildings_listed`, `entry_median`) stay in the header and are empty. |
| `price-index.json` | — | the same November 2026 medians with the previous field names; statistics the November snapshot does not publish are `null` |
| `berlin/berlin-entry-price-distribution-2026-10.csv` | — | placeholder: individual entry prices are not published |

`price-index-by-type.csv` and `berlin/berlin-office-price-index-2026-10.csv` were removed. The rows that remained after the prohibited October series were dropped contradicted the vetted November 2026 hot-desk medians. The published figures are in [`november-2026/`](november-2026/).

`berlin/` keeps only the entry-price placeholder. The current Berlin median is in [`november-2026/`](november-2026/); see also [`berlin/README.md`](berlin/README.md).

Prices in the root tables are the vetted hot-desk median per desk per month, in EUR.

## Method

- Source: prices published by the operators on their own websites, collected
  per listing on CoworkingView. No survey and no asking prices from brokers.
- A figure is published only when at least 5 price points stand behind it.
  Cities and types below that floor are left out, not estimated.
- Each city's live page explains the figure and lists the spaces behind it:
  see `source_url`.

## Licence and citation

The Price Index and catalogue data in this repository are licensed
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (full text in
`LICENSE`). The licence covers the CoworkingView Price Index and catalogue
data in these files: prices and price statistics, space and operator names,
and descriptions written by CoworkingView. It does not cover, and these files
do not contain: photos, logos, reviews or ratings, data obtained from Google,
or any other content of coworkingview.com, its API or MCP server, which remain
subject to their own terms (coworkingview.com/en/terms, section 9). Names are
included for identification only; no trademark rights are licensed.

Attribution — credit "CoworkingView" with a link:

> Source: CoworkingView — Coworking Price Index,
> https://coworkingview.com/en/tools/price-index. CC BY 4.0.

Cite this snapshot as:

> CoworkingView (2026). Coworking Price Index, November 2026.
> https://coworkingview.com/en/tools/price-index.
> Tables: november-2026/. CC BY 4.0.

The October 2026 Berlin per-type file is no longer published here.
Its Zenodo concept DOI was 10.5281/zenodo.23441028.

The live figures are on the website, and also served by
`https://coworkingview.com/api/price-index` (JSON) and the MCP server
`https://mcp.coworkingview.com/mcp`; those two services are governed by the
CoworkingView Terms, not by this licence.

Wikidata: [Q141749363](https://www.wikidata.org/wiki/Q141749363) (dataset), published by
[CoworkingView (Q141749338)](https://www.wikidata.org/wiki/Q141749338).

Regenerate: `node scripts/export-open-dataset.mjs` in the CoworkingView repo.
