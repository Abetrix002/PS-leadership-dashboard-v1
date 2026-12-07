# Leadership Dashboard v2 · visual design upgrade

Same content, data, query params and Daily / Monthly visits cards as v1 (`../leadership-dashboard-v1/`, untouched and still the deployed one). v2 raises the visual design: a clear first read, one number scale, one colour system, calmer charts, brand focus and motion rules. Not deployed.

Evidence of the two skills used: `SKILLS-APPLIED.md` (Intent evaluate scorecard of v1, UI/UX Pro Max queries and where each landed, what was rejected). Checks: `fontcheck.json` (0 violations in 11 views), `contrast.json` (0 failures). Screenshots at DPR 2 in `screenshots/`, side by side in `screenshots/before-after-1440.png`.

Run: `cd design/leadership-dashboard-v2 && python3 -m http.server 8765`, open `http://127.0.0.1:8765/index.html`. `src.html` is the source; `python3 build.py` inlines the Lucide icons into `index.html`. Query params are unchanged: `lang=ar`, `tv=1`, `dev=1`, `rows=12`, `state=loading|empty|error`, `period`, `zone`, `m`.

## Changelog v1 -> v2

1. **"Today at a glance" hero band** (brand wine, new). Three numbers: Visits today (38 of 79, 48% of plan, 90% target marker), December so far (325 of 2,133, behind by 29, projected finish), Needs attention (3 of 4 merchandisers, with names and status pills). It is the first read; everything below supports it. The numbers come from the same `derive()` as the cards, so they cannot disagree.
2. **Supporting KPIs are lighter.** Smaller tile, 28 px values, a 4 px status edge (green / amber / red / wine / neutral) instead of equal-weight tinted boxes.
3. **One number scale:** hero 56, card headline 44, KPI 28, foot 20, body 16, meta 14 (TV 64 / 60 / 40). Tabular figures everywhere. Units and "of N" are lighter weight and quieter in colour.
4. **One semantic colour system.** Wine = brand and data. Green = on target. Amber (text #7a5600) = attention. Red = problems only. Blue = the Moving status only. Card-header tiles are all neutral wine tint (v1 used wine, gold and blue for decoration).
5. **Charts:** rounded bar tops, lighter 1 px grid, a real baseline, 2 px plan line (was 3), 1.5 px dashed target line, direct value labels on today (38) and December (325). Both charts are 280 px tall and, through a CSS subgrid, the Daily and Monthly cards share header, headline, progress, legend and chart rows, so the chart baselines line up at every width where they sit side by side. Fixed a v1 bug: the Arabic "الهدف 71" target pill label spilled outside its pill.
6. **Spacing:** 8 px scale (gap 24, KPI gap 16, card padding 24), radius 16.
7. **Table, Right now, map:** row hover and focus tint, active sort in wine, status-coloured chevron nudge on hover, 12 x 16 px cell padding; sticky header unchanged and verified with `?rows=12`.
8. **Focus and motion:** focus ring is brand wine, 3 px solid (9.8:1 on white); gold on the wine hero and app bar. 180 ms ease-out on hover changes. `prefers-reduced-motion` turns transitions and scrolling animation off. `touch-action: manipulation` on controls.
9. **States:** loading shows a hero skeleton (no layout jump); empty shows the hero with dashes and "No data yet"; error is unchanged.
10. **TV mode (1920 x 1080, no scroll):** hero is a compact one-row strip (values and pills, no bars), the Daily and Monthly headline rows are hidden because the hero already carries them, legends trimmed to two items, map and chart heights reduced. Page height measures exactly 1080.

## Changelog: v2 fix round

Backups: `index.pre-fix2.bak.html`, `src.pre-fix2.bak.html`. All numbers unchanged (38 of 79, 48%, 325 of 2,133, 29 behind, 1,937, 73.2, 6 of 25, 287 vs 365, 71.8, 22, 2 of 4, 08:22, 2, 7 min, 23 of 36).
- **F1:** the hero is the single home for the headline numbers. Daily and Monthly cards no longer have the big headline row, the progress bar or the "33 more / On pace for" caption. Cards now run title + one-line subtitle, legend, chart, 3 footer stats. "Target 71" and the dashed projected-finish bar stay on the charts. Hero title is "Today and December at a glance" with "Not affected by the period filter" on the same line.
- **Hero height:** 326 px to 236 px at 1440 and 1280 (3 columns and 56 px figures kept; tighter padding, smaller alert rows, shorter "On pace" line).
- **F2 KPI tiles:** one fixed grid in all 5 tiles: title row, value (left) + 72 px sparkline (right edge, same baseline), one sub-line, one delta line. All tiles 165 px high at 1440 and 1280. Copy shortened ("1 fewer · worse"); the full sentence and "vs yesterday" are in each tile's tooltip (title attribute). The three progress bars inside KPI tiles were removed so every tile has the same rows (the number and sparkline carry the same information).
- **F3:** subgrid row forcing removed; subtitles are one line ("Last 30 days · follows City, Zone, Merchandiser") at 1440 and wrap equally in both cards only below 1366 px.
- **Legends:** Daily is 3 items (Visits done, Below target, Friday), with "Daily plan" and "Today 38" labelled directly on the chart. Monthly is 3 items on one line (Visits done, December so far, Projected finish) with "Plan" labelled on the chart. The monthly plan value 2.1k is no longer printed (it is in the tooltip and table); it collided with the November label.
- **F5:** empty state, cards shrink to content (318 px high now; QA measured about 150 px of dead space before) with a centred message. Items 5 and 10 above and open question 1 describe v2 before this round; this changelog supersedes them.
- **F6:** SKILLS-APPLIED.md header explains verdicts instead of scores, and that the tabular-figures check was visual.
- **F7:** every screenshot re-shot from this final build at DPR 2, including close-ups, tooltips, table view, both focus rings, rows12 sticky header and `before-after-1440.png` (v1 left, v2 right).
- **F4:** no action, no interactive element was added to the hero.
- Check: `fontcheck.json` 0 violations in 12 views (also asserts KPI title lines, equal tile heights, no overflow, TV page height 1080). Mobile (under 900 px) lets the KPI sub-line and delta wrap instead of truncating.

## What did not change
All v1 elements, copy, data, sorting, search, view-as-table, tooltips, keyboard chart reader, Arabic RTL, and the illustrative-data label.

## Checks run (after the last edit)
- `fontcheck.json`: 0 violations at 1440, 1280, 768, 390, TV 1920, Arabic 1440 and 390, loading, empty, error, `rows=12`, `dev=1`. Scans every text node and SVG text (effective px), uppercase, letter-spacing, box-shadow, filter, backdrop-filter, Lucide icon size (20 px or more), map label overlaps, horizontal scroll. Min text is 14 px.
- `contrast.json`: computed WCAG ratio for every text node in 12 views (lowest 5.72:1, 0 failures) plus the focus ring, hero bars, status stripes, pills and chart marks (all pass).
- Keyboard: Tab order reached filters, KPI cards and table rows with the wine ring visible (pressed real Tab keys). Sorting, view-as-table, tooltips (pointer and keyboard) work.
- No CDN: the only URLs in `index.html` are the SVG namespace. Fonts and icons are local.

## Open questions
1. **Hero vs card duplication.** The hero repeats 38 of 79 and 325 of 2,133 that the Daily and Monthly cards also show. I kept both because the brief keeps those cards. Alternative: drop the headline row inside the cards and let the hero own the numbers (saves about 110 px on desktop; TV already does this).
2. **"Needs attention" rule.** Today it counts merchandisers who are idle 30+ min or not checked in. Should missed visits or low poster counts also count? Needs an ops decision.
3. **Hero follows today and December, not the Period filter**, same as the Daily and Monthly cards. If leadership wants the hero to follow the period, say so.
4. **Partial-failure state** (some widgets load, one fails) is not designed in v1 or v2. Intent `fortify` flags it as the most overlooked state. Needs a decision on per-widget retry.
5. **Hero height** is about 326 px at 1440, a third of the first screen. If the client wants more of the map above the fold, the "Today at a glance" title row and the bar captions can go.

## Not verified
- Real device TV (only a 1920 x 1080 viewport).
- Screen readers (VoiceOver, NVDA); only the semantics were reviewed.
- Reduced-motion was checked in CSS, not by toggling the OS setting.
- A row sitting exactly under the sticky table header while tabbing.
- Tabular-figure glyph widths were checked by eye, not measured.
- Chrome only; Safari subgrid support (16+) assumed.

---

# Below: v1 README (kept for reference; paths and text describe v1)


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

## Changelog: final touch before deploy
- Daily chart: the "Today 38" label moved from above the bar (it crossed the plan line and neighbouring bars) onto the date axis, end-aligned to the today bar; a date tick closer than 90px (150px on TV) to it is skipped. Checked at 1440, 1280, 390, TV 1920, EN and AR: label inside the chart, no text overlap, no text under 14px.
