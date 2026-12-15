# Traffic Calming – Decision Log

## Exploratory Data Analysis

| | Action | Reason | Rows affected |
|---|---|---|---|
| 1 | Checked selected variables for missing values | Required for correlation analysis and charts | 0 removed |
| 2 | Kept schools with zero collisions and schools with no calming features | Zero is a valid value for both; dropping them would bias the comparison | 666 with zero collisions, 76 with no calming kept |
| 3 | Created `inner_outer` from `borough_code` using the ONS inner London definition (E09000001, 007, 012, 013, 014, 019, 020, 022, 023, 025, 028, 030, 032, 033); all other E09 codes are outer London | Inner London has more roads, more children walking and more calming, so it is a likely confounder | 631 inner, 1,041 outer |
| 4 | Created `calming_per_km` = `calming_features` / (`total_road_length_m` / 1000) and used it for the main charts | The raw count scales with road length (r = 0.46), and road length also drives collisions (r = 0.26) | All 1,672 |
| 5 | Created `collisions_per_km` = collisions / (`total_road_length_m` / 1000) | Allows for schools with more road within 400m having more chances for collisions | All 1,672 |
| 6 | Grouped schools into quintiles (five equal-sized groups) of `calming_per_km`: 0.0–1.1, 1.1–2.5, 2.5–4.5, 4.5–6.9, 6.9–14.6 per km | Collisions are a small whole-number count, so a scatter plot overplots; equal-sized groups give comparable confidence intervals | 335 / 334 / 334 / 334 / 335 |
| 7 | Compared mean collisions per school (with t-based 95% CIs) instead of medians | Most schools have 0–2 collisions, so medians hide differences | All 1,672 |
| 8 | Also compared % of schools with at least one collision (Wilson 95% CIs) | A second view not affected by a few high-count schools | All 1,672 |
| 9 | Did not draw inner/outer groups with fewer than 20 schools | Their means are too uncertain (smallest group drawn: 29 inner London schools in the bottom quintile) | 0 not drawn |
| 10 | Flagged `calming_per_km` outliers using the 1.5 × IQR method | Identify unusually dense calming or short road lengths inflating the per-km value | 7 flagged (above 13.4 per km) |
| 11 | Retained flagged outliers | Real features: 83–148 features on normal road lengths (6.0–10.2 km), not a short-road artefact | 0 removed |
| 12 | Jittered `pct_20mph` by up to ±1.5 points in the calming vs 20mph scatter (7.6) only | Makes the spikes at 0% and 100% visible; no values are changed in the analysis | Chart only |
