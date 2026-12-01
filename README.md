# Healthy Hoof – Herd Lameness Report
**Version 0.1.2 · development prototype**

A dependency-free static browser application for comparing one to three New Zealand dairy seasons. No server, database, login, third-party scripts or analytics are required. Data is held in browser memory until the page is refreshed or closed.

## Try locally
Open `index.html` in Chrome or Edge. Click **Try fictional demo data**, then **Generate / refresh report**. No installation is required.

## Deploy to GitHub Pages
Create a separate repository (for example `healthy-hoof-report`). Upload `index.html` and this README to its root. In repository Settings → Pages, select Deploy from a branch, `main`, `/ (root)`, and save. GitHub provides the public URL. The code is public on a public repository; do not upload actual client registers, screenshots containing identifying information, or generated client reports to the repository. Obtain appropriate organisational approval before using real client data.

## Use with farm data
1. Export the full MINDA QVPX Treatment Register as CSV, retaining headers. For multiple seasons select all files at once, or use one combined export. All must relate to the same herd. Excel files are not supported; save as CSV first.
2. Required headers from the source workbook: Animal No, Condition, Created Date, Treatment Used. Areas Affected and IsHistoricAnimal are optional. NZ day/month/year, ISO dates, common text month dates and Excel serial dates are supported.
3. Set the latest season start year and select one, two or three consecutive seasons. Enter peak herd, annual herd kgMS and milk price for each. Confirm coverage only if the export includes the full comparison period; missing events cannot be inferred from register dates alone.
4. Review condition/treatment groups. Known clinical conditions count even if the only treatment is trimming. Generic lameness with Trimming of Hoof counts as clinical unless inferred as mob trimming. Explicit routine/preventative trims are separate. Unrelated records are excluded. Mob groups are date-specific; other overrides apply to their displayed condition/treatment group. Changing mob settings clears overrides.
5. Generate the report, print/save PDF through the browser, or export the included clinical records as CSV. Re-generate after modifying inputs. New report resets all data.

## Definitions and assumptions
- Season: 1 June–31 May. Matched season-to-date uses the same month and day in each selected season (29 February becomes 28 February in non-leap years).
- Recorded lame cows: distinct animal identities (Birth ID where available, otherwise cow number) in included clinical records per season; not verified incidence across a changing herd. Historical animals remain included. Reused animal numbers can undercount individuals.
- Estimated episodes: a new episode starts when the gap from the previous clinical record for that animal exceeds the selected threshold (default 14 days); same cow/day groups together. Not a validated clinical recurrence definition. Different feet may be merged; season boundaries may split an episode.
- Lesion and treatment breakdowns are treatment-register row counts, not separate episodes. Missing/invalid dates or missing animal numbers are excluded from clinical calculations.
- Identical normalized full rows repeated across files are omitted by default; identical rows within a single file are retained. Toggle this off if necessary. Different export schemas may prevent duplicate matching.
- Cost assumptions start from the v2.0 calculator: 15% annual production loss per unique lame cow, 280 lactation days, 7 modelled discard days per Metacam row, $116.40/antibiotic row, $22.95/other recognised NSAID row, $30.68/Metacam row, $108.33 vet/farm allowance, $22.325/preventative trim. Allowance defaults to per estimated episode rather than per row; select original row-based method if desired. All figures are adjustable economic assumptions, not current prices, veterinary dosing or withholding guidance. Unrecognised drugs, blocks and other interventions have no separate price. Milk discard may be overestimated by overlapping courses. Season-to-date production loss is annual-equivalent for the recorded cows, not actual loss incurred so far.
- Full-season coverage must be confirmed by the operator; provisional results must not be treated as complete. No-data seasons show blank values unless explicitly confirmed. No culling, fertility or labour breakdown is calculated beyond the generic allowance.

## Validation status
Tested in Chromium with fictional CSV rows for June/May boundaries, duplicate-day treatment grouping, repeat episodes, clinical trims, preventative trims, mastitis exclusion, invalid dates, historic animals, matched season-to-date and the legacy production-loss formula. The original spreadsheets contain empty registers: actual QVPX export compatibility, clinical coding and cost assumptions still require validation with representative de-identified farm data. No hosted site has been deployed.

## Changes in v0.1.1

- Higher-contrast blue, orange and teal season lines; distinct circle, square and diamond markers.
- Legend matches the line and marker styling; provisional coverage remains dashed. Hover over a marker to see its monthly count.
- No changes to report calculations or classification rules.

## Changes in v0.1.2
- Default mob rule: more than 8 distinct cows on one date whose records are exclusively generic/blank-condition Trimming of Hoof. Known lesions and cows with any other recorded treatment that date are excluded from the inference. Generic clinical trim outside a mob remains clinical; blank condition outside a mob remains review. Threshold adjustable; inference can be disabled. Date-specific inferred groups can be overridden. Counts are estimates, not confirmation of preventative intent.
- Cow history flags: current plus previous season, current plus earlier season, multiple estimated episodes in any selected season, multiple clinical records. Prior selected seasons use full available season data, latest uses the selected period. Search and latest-only filter; separate full CSV export. Birth ID preferred, number-only matching provisional; ambiguous numbers without Birth ID excluded from history links. No actual farm data validation yet.
