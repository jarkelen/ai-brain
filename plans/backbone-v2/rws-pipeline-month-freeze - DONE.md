# RWS pipeline month freeze

Status: Ready for verification

## Goal

Keep older pipeline values fixed by default in the summary, drill-downs, and Excel export. Refresh the previous calendar month and keep three rows live across all past months of the report year.

## Steps

- [x] Comment out the forced 2026 recalculation in `ProjectsIterator` (currently line 544). Keep its existing behavior otherwise. The previous calendar month is recalculated, older past months reuse cached rows when available, and missing past rows are calculated. The current and future months remain placeholders.
- [x] Add `freeze: true` to `RwsIterator#get_pipeline_iterations`. In freeze mode, calculate ordinary rows only for the previous calendar month if it belongs to the report year. Preserve saved values for older months and leave current and future months unrefreshed. Use the actual previous calendar month so a January run targets December of the previous year. With `freeze: false`, retain the existing full recalculation.
- [x] Always recalculate `Verschil Opbrengst deliverables`, `Verschil gerealiseerde kosten`, and `Gefactureerd totaal` from current source data for every past month of the report year. Use fresh inputs for both sides of each difference without changing the displayed frozen rows.
- [x] Persist the final monthly values and supporting detail. Use the same saved data for frozen summary cells, monthly drill-downs, and Excel exports. Apply the three live-row exceptions in all three views. Carry forward the saved OHP balance into the refreshed month and rebuild annual totals from the resulting monthly values, preserving each row's aggregation rule.
- [x] John verifies historical pipeline figures and detail before the freeze is applied. Refresh total resources and run `get_pipeline_iterations(freeze: false)` for each verified report year to seed monthly detail. Until seeded, older months show saved summary amounts.
- [x] John verifies a regular refresh, an older report year, the January-to-December rollover, and a full recalculation. Edit historical source data and confirm that only the three live rows change and that drill-down and Excel totals match the summary.

## Unresolved questions

None.
