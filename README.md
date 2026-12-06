# Leadership Dashboard v1 · redesign mock

Petromin Super Stars leadership dashboard: audit of the current screen (`AUDIT.md`) and a redesigned, clickable mock with two new cards, **Daily visits** and **Monthly visits**.

All data is **illustrative**. Today is Sunday 6 Dec 2026, 15:47. It is labelled once, quietly, at the bottom of the page.

## Run

```
cd design/leadership-dashboard-v1
python3 -m http.server 8765        # then open http://127.0.0.1:8765/index.html
```

`index.html` also opens straight from disk. It is a single file with fonts in `fonts/` and the Lucide icons inlined as an SVG sprite (copies in `icons/`). It has no CDN and no chart library.
`src.html` is the readable source; `python3 build.py` inlines `icons/*.svg` into it to produce `index.html`.

## Query parameters

| Param | Effect |
|---|---|
| `lang=ar` | Arabic, RTL, charts and icons mirrored |
| `tv=1` | TV variant for 1920x1080: bigger type, no filters, no scrolling |
| `state=loading` / `empty` / `error` | Skeleton, no visits or no plan, service error |
| `dev=1` | Floating state and language switcher (excluded from the font check) |
| `period=week` etc., `zone=z1`, `m=fahd` | Preset filters (the same filters are all clickable in the page) |

## Design decisions

1. **Order follows the questions leadership asks**: how are we doing (KPIs), is it normal and where will we end (Daily and Monthly visits), where is everyone right now (map and list), who needs me (table).
2. **One filter bar.** Period as a segmented control with full labels, then City, Zone, Merchandiser. "Custom" reveals two date inputs, so there is no more empty date field. A chips row says what is applied and has Reset.
3. **The "Visits done" tile is removed from the KPI strip and folded into the Daily visits card.** Same number (38 of 79), bigger, with a progress bar and the 90% target marker. Keeping both would show 38/79 twice, one screen apart. The period-scoped visit numbers for week, month and year are still in the table's Visits column, and the Monthly card carries the month. *Alternative if the client disagrees:* keep the tile and drop the headline from the Daily card. I do not recommend it.
4. **Daily and Monthly follow City, Zone and Merchandiser but not the period.** They are fixed trend views (30 days, 12 months), and a period of "Today" would collapse them to one bar. A subtitle in each card says so in plain words (14 px). *If the client wants a period rule:* "This year" is the only period where the Monthly card could sensibly narrow.
5. **One semantic colour system.** Red only for problems (missed, idle, worse). Green only for on target or better. Gold for attention and "now" (today bar, posters, GPS warning). Blue only for the "Moving" status. Brand wine is the data colour for bars. Colour is never the only cue: icons, labels, outlines and hatches say the same thing.
6. **One status component.** The pill (icon, colour, label) is the same in the map legend, the "Right now" counts, the list and the table. Pins use the same colour as the pill.
7. **Gold is never text on white.** Gold-family text uses #7a5600 (6.65:1). The gold bar has a 2 px ink outline (the gold fill alone is 1.97:1 on white, so it is not relied on). See `contrast.json`.
8. **Map is a muted brand-tinted illustration** (warm land, pale sea, zone tints). It stands in for a real tile layer: a real build should use a muted or custom-styled tile provider. Pins and labels are placed to never overlap (script checked).
9. **TV mode** drops the filter bar, the Right now list, the footers and sparklines, and puts Daily, Monthly and Live map on one row. Type is 18 px minimum and bigger for headline numbers. It fits 1920x1080 without scrolling (measured page height 1080). The legend is trimmed to three items in TV mode and the map legend is hidden; map pins still carry icon and label.
10. **Table**: 7 columns with one-line headers, sortable (aria-sort), searchable, sticky header, row click to detail, default sort by status so problems come first. Below 900 px the rows become cards.
11. **Charts** are inline SVG drawn at 1:1 pixels so text stays 14 px or more at every width. Each has `role="img"` plus a written summary in `aria-label`, a keyboard reader (focus the chart, use arrow keys, Home and End, aria-live), a hover tooltip, and a "View as table" toggle.

## What changed vs the current screen

| Area | Current | New |
|---|---|---|
| Brand | None | App bar, wine-dark with gold rule, logo, Space Grotesk and Noto Sans Arabic |
| Filters | 2 rows, truncated tabs, empty date field, no reset | 1 bar, full labels, Custom range on demand, chips and Reset |
| KPI labels | Uppercase, letter-spaced, about 11 px | Sentence case, 14 px or more, icon tile |
| KPI strip | 6 equal tiles, no deltas, 1 drill-down | 5 tiles, progress, delta with arrow and "better/worse", sparkline, all tiles link |
| Visits | A number in a tile | Two chart cards: Daily (30 days) and Monthly (12 months) |
| Red | Alert and progress | Problems only |
| Map | Default OSM, overlapping tooltips | Muted brand map, no overlaps, legend equals pills |
| Right now | Half empty | Status counts, search, last shop, GPS warning band, quick link |
| Table | 11 columns, 2-line headers | 7 columns, sortable, searchable, sticky header, target marker explained |
| States | Default only | Loading, empty, error, Arabic RTL, TV |

## Card definitions

Let `plan_day` = planned visits for the selected scope (79 for all four merchandisers), `target` = 90%.

**Daily visits**
- Headline: `done_today of plan_day`, `% of plan = round(done_today / plan_day x 100)`. Today: 38 of 79 = 48%.
- Target marker: 90% of the bar. "N more visits to reach the target" = `round(0.9 x plan_day) - done_today` = 71 - 38 = 33.
- Chart: last 30 days, today highlighted. A solid line is the daily plan. Fridays have no plan and are hatched. A day is **below target** if it is a working day (not Friday), completed (not today), and `done < round(0.9 x plan_day)`.
- Footer: average per working day = mean of completed working days (73.2). Best day = highest completed day, latest wins a tie (79, 23 Nov). Days below target = count / completed working days (6 of 25).

**Monthly visits**
- Headline: month-to-date done (including today's partial) of `monthly plan = working days in month x plan_day` (27 x 79 = 2,133). 325 of 2,133 = 15%.
- Pace: `projection = (done on completed working days / completed working days) x working days in month` = 287 / 4 x 27 = 1,937 (91% of plan, 196 short). Today's partial day is left out so the projection is not dragged down mid-shift.
- Ahead or behind: `done on completed working days - completed working days x plan_day` = 287 - 316 = **29 behind**.
- Chart: last 12 months (Jan to Dec 2026), plan as a tick per bar, December partial in gold with a dashed outline up to the projection.
- Footer: "vs same point last month" = 287 (1 to 5 Dec, 4 working days) vs 365 (1 to 5 Nov, 5 working days), and the fairer per-working-day comparison 71.8 vs 73.0.

## Mobbin references

Eight screens from `references-leadership-dashboard/mobbin/`. All were opened from the 1920 px files and viewed at full size (the viewer shows them at 50% scale). None were thumbnails. Only patterns were borrowed; colours, type and brand are Super Stars.

| Screen (seen at full size) | Pattern borrowed | Where it went |
|---|---|---|
| 01 Cloudflare, KPI tiles | Value, delta and a sparkline in every tile; one filter row | KPI strip tiles (value, delta, sparkline), single filter bar |
| 02 Semrush, summary and trend | Coloured up/down deltas, filter chips row, hover tooltip on a trend chart | Delta lines with arrow and "better/worse", the active-filter chips row, chart tooltips. Metric tabs were **not** used: the cards each show one metric |
| 03 Pipedrive, monthly goal bars | Per-month goal marker and a value label on each bar | Monthly visits: plan tick per month and k-labels above each bar (hidden under 40 px band width on mobile) |
| 04 Causal, target line | Dashed target line with an inline "Target: 120" label | Daily visits: dashed 90% target line with an inline "Target 71" label (gold, not red) |
| 05 Midday, chart cards | Title, big headline number, small legend, then chart, side by side | Card anatomy for both new cards: title, headline, progress, legend, chart, footer. The dashed average line was **not** used (the footer carries the average) |
| 06 Shopify Live View, map and KPIs | Muted map as the canvas, a "Just now" live badge | Muted map, "Just now · 15:47" badge top-left. Stacked KPI tiles over the map were **not** used (the KPI strip is above) |
| 07 Felt, muted map and status legend | Light map with status dots and a legend | Muted tinted map, status legend. The legend sits below the map instead of on top of it so it never covers a pin |
| 08 Navan, live map and people panel | Map plus a side panel with a count header and a search field | "Right now" panel: status counts, search field, list. The time scrubber was **not** used |

## Accessibility and checks

- `fontcheck.json`: 0 violations across 1440, 1280, 768, 390, TV 1920, Arabic at 1440 and 390, and the loading, empty and error states. It checks computed font size of every text node and SVG text (minimum 14 px), uppercase, letter-spacing, box-shadow, filter, backdrop-filter, Lucide icon size (20 px or more) and map label overlaps.
- `contrast.json`: computed WCAG ratios for text and pill pairs. Lowest text pair is 5.72:1. The only fail is the gold fill on white (1.97:1), which is never used for text and always carries an ink outline when it is a data bar.
- Not tested: a real screen reader, a real keyboard pass beyond the chart arrow keys, real devices. Browser tested: Chromium via CDP only.

## Open questions for the client

1. **Daily plan source.** Is the daily plan the sum of the route plans for that day? Does it change mid-month (new shops, leave)? The mock uses 79 on every working day.
2. **Monthly plan source.** Is it working days x daily plan, or a separate monthly target? The mock derives it and uses different daily plans earlier in the year (60 up to 79).
3. **Weekend rule.** The mock treats Friday only as a weekend (as briefed) and Saturday as a working day. Is that right for all merchandisers, and what about holidays and Ramadan hours?
4. **Where does the 90% target come from?** One global number, per zone, per merchandiser? Does it apply to the day, the month, or both?
5. **Time per shop target of 8 min.** The mock assumes shorter is worse (rushed visits). Is that so, or is shorter better (efficiency)?
6. **Shared routes.** When two merchandisers share a car and route, should the Daily card count the visit once (as the mock does) or per person?
7. **"Missed on planned day".** Counted at shift end only, or live? The mock uses skipped or unvisited shops of checked-out merchandisers.
8. **Cities.** Only Jeddah in the pilot. Is a second city coming? The City filter has a disabled placeholder.

## What is illustrative

Everything. The names, zones, shops and codes follow the current screen (Fahd, Firas, Abdullah, Rayan; WJ2306 and similar), but all numbers beyond "today 38 of 79" are invented: the 29 daily values, the 12 monthly values and their plans, yesterday's deltas, sparklines, shift times, distances and the map geometry. Deltas stay the same when you change a filter. The week, month and year periods scale today's numbers (rough multipliers), they are not real aggregates.

## Status colour rule (pills and KPI deltas)

One rule everywhere, so colour never contradicts the arrow or the sentence:

- **Green** = on or above plan (or better than the comparison period).
- **Gold / attention** = behind but recoverable: Monthly projection is 80% or more of plan; KPI delta worse than the comparison but the metric is still within 80% of its target (shift start up to 30 min late; missed visits under 5% of plan; time per shop 80% or more of the 8 min target).
- **Red** = a real problem: Monthly projection under 80% of plan; on duty under 80% of the roster; shift start more than 30 min late; missed visits 5% or more of plan; time per shop under 80% of target.

Applied: Monthly "Behind by 29 visits" is now gold (projection 91%). KPI deltas: On duty red (2 of 4 = 50%), Shift start gold, Missed visits gold, Time per shop gold, Posters green. The Missed visits tile and value follow the same colour.

## Query parameters added in the QA fix round

- `?rows=12` shows 8 extra illustrative merchandiser rows in the table only (KPIs, map and cards stay on the 4 real rows), to demonstrate the sticky header. Default stays 4.
- `?dev=1` is the only way to show the state switcher; the empty white circle is gone.

## Changelog: QA fix round

Backup: `index.pre-qa-fixes.bak.html` (built page) and `src.pre-qa-fixes.bak.html` (source). Edit `src.html`, then run `python3 build.py`.

- F1 AR charts: y labels are forced left-to-right and sit in a reserved gutter on the mirrored side (plot area narrowed); scripted check finds 0 label/bar intersections EN and AR.
- F2 AR bidi: every fraction/range is in `<bdi dir="ltr">` (Posters, Visits, Shift range). For "N of M" sentences in Arabic each number is its own `<bdi>` so the order follows Arabic reading (wrapping "2 من 4" whole in LTR would reverse its meaning); headline, footer and tooltip numbers isolated.
- F3 December "325" now sits above the gold bar; "2.1k" plan label added above the plan tick; December is always labelled on the x axis.
- F4 pill colour rule above.
- F5 `.dev[hidden]{display:none}`.
- F6 map labels are measured and flipped or placed below the pin so they stay inside the map; Daily shows the last 14 days under 480px wide (subtitle says so).
- F7 "Target 71" pill moved above the plot with a dashed-line sample; TV gutter widened (80px) and y ticks thinned.
- F8 one active tooltip at a time across both charts.
- F9 `?rows=12` (see above).
- F10 all screenshots re-shot at DPR 2.
- F12 "Visits" axis title in both charts; units also in the subtitles.
- Nits: no double space in pin labels; "36 min" and "4 h 11 min" everywhere; empty-state KPI tiles aligned (they were offset by two-line titles).
- Review notes: KPI titles shortened to one line (Shift start, Missed visits, Time per shop, Posters (2+)), detail moved to the sub-line; one line at 1440 and 1280 (still two lines at 390, where tiles are about 165px wide); Daily x axis labels today's bar "Today" (ticks now count back from today); Monthly legend, subtitle and tooltip say the number is visits done.
- Brand yellow: no gold icon sits on a dark wine surface in this dashboard; the only gold on dark is the logo star (#e6b103). No f6cf45 / 5a4308 / olive variants found. `--gold-hover` #f0c21f is only the gold button hover fill. Light surfaces keep #7a5600 on #fcefc7.
