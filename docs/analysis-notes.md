# Measured analysis notes

These values come from the supplied `train.zip`: 1,458,541 trips inserted; 65 invalid passenger counts and 38 pickup/drop-off coordinate pairs outside the broad NYC envelope excluded. Of the retained trips, 122 have estimated speed over 120 km/h or straight-line distance over 100 km; 2,074 have duration over four hours. These are kept and flagged for review. The 103 excluded rows are a small portion of the 1,458,644 source records. Check `data/load_report.json` for the run summary.

The maximum recorded duration is 3,526,282 seconds (about 40.8 days), which motivated keeping long-duration rows but flagging them for inspection rather than dropping them without review.

## Candidate insight 1: pickup volume peaks in the evening

The hourly rollup shows the highest pickup volume at 18:00 (90,594 trips) and the lowest at 05:00 (14,996 trips), a ratio of about 6.0 to 1. Use the “Trips by pickup hour” chart. This shows a strong difference in observed trip volume by hour in this six-month sample. The data does not establish why the pattern occurs.

## Candidate insight 2: Friday has the largest weekday trip count

Friday (weekday index 4) has 223,514 trips, while Monday (index 0) has 187,402, about 19.3% fewer than Friday. Average duration is 16.50 minutes on Friday and 14.96 minutes on Monday. Use the weekday comparison and explain that trip records alone do not identify the causes of the difference.

## Candidate insight 3: one Midtown coordinate cell leads pickup counts

The most frequent 0.01-degree pickup grid cell is centered near 40.755° N, 73.975° W, with 90,048 trips (about 6.2% of loaded records). The next cells are nearby Manhattan coordinates, consistent with concentrated pickup activity in central Manhattan. These are coordinate grid cells, not official taxi zones; the spatial aggregation and broad NYC clipping affect this result.

## Evidence still to capture

Take screenshots from the running dashboard with the relevant chart visible. Include the filters and selection used. The figures above can change if the cleaning policy or data version changes; regenerate this file's values after changing either.

