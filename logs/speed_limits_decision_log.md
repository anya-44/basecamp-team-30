# Speed Limits – Decision Log

## Exploratory Data Analysis

| | Action | Reason | Rows affected |
|---|---|---|---|
| 1 | Checked selected variables for missing values | Required for correlation analysis and charts | 0 removed |
| 2 | Kept schools with zero collisions | Zero is a valid outcome; dropping them would bias the comparison | 666 kept (39.8%) |
| 3 | Created `inner_outer` from `borough_code` using the ONS inner London definition (E09000001, 007, 012, 013, 014, 019, 020, 022, 023, 025, 028, 030, 032, 033); all other E09 codes are outer London | Inner London has more roads, more children walking and more 20mph roads, so it is a likely confounder | 631 inner, 1,041 outer |
| 4 | Grouped `pct_20mph` into five bands: 0–25%, 25–50%, 50–75%, 75–<100% and exactly 100% (each band includes its lower bound) | `pct_20mph` is lumpy (spikes at 0% and 100%), so a scatter plot overplots; exactly 100% gets its own band because 31% of schools are there | 369 / 104 / 170 / 508 / 521 |
| 5 | Compared mean collisions per school (with t-based 95% CIs) instead of medians | Most schools have 0–2 collisions, so the median is 0 or 1 in almost every band and hides differences | All 1,672 |
| 6 | Also compared % of schools with at least one collision (Wilson 95% CIs) | A second view not affected by a few high-count schools | All 1,672 |
| 7 | Created `collisions_per_km` = collisions / (`total_road_length_m` / 1000) | Schools with more road within 400m have more chances for collisions (road length vs collisions, r = 0.26) | All 1,672 |
| 8 | Did not draw inner/outer groups with fewer than 20 schools | Their means are too uncertain (inner London: 0 schools at 0–25%, 1 at 25–50%) | 1 school not drawn in 7.4 (kept in all other analysis) |
| 9 | Flagged `pct_20mph` outliers using the 1.5 × IQR method | Check for impossible values | 0 flagged (bounds lie outside 0–100%) |
| 10 | Flagged `child_ped_collisions` outliers using the 1.5 × IQR method | Identify unusually high collision counts | 23 flagged (more than 5 collisions) |
| 11 | Retained flagged collision outliers | They are real police-recorded collisions, mostly near busy inner London roads | 0 removed |
| 12 | Summarised boroughs by median `pct_20mph` and mean collisions; kept the City of London (1 school) but noted it as unreliable | Shows how much of `pct_20mph` is set by borough policy (78% of its variation is between boroughs) | 33 boroughs |
