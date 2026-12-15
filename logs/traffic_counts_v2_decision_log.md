# Traffic Counts (v2) – Decision Log

Decisions for `notebooks/visualisation/traffic_counts_v2.ipynb`. The original
notebook and its log (`traffic_counts_decision_log.md`) are unchanged.

## Exploratory Data Analysis

| | Action | Reason | Rows affected |
|---|---|---|---|
| 1 | Excluded schools with missing traffic data from the main analysis | Required for correlation analysis and charts | 642 removed (38.4%) |
| 2 | Compared schools with and without a traffic count before excluding them (table in section 3.2) | The excluded schools are mostly outer London (only 21% inner vs 48%) with fewer collisions (mean 0.95 vs 1.29; 50% vs 66% with at least one), so the analysed schools are not representative | 1,672 compared |
| 3 | Kept schools with zero collisions | Zero is a valid outcome; dropping them would bias the comparison | 348 kept (33.8% of analysed schools) |
| 4 | Created `inner_outer` from `borough_code` using the ONS inner London definition (E09000001, 007, 012, 013, 014, 019, 020, 022, 023, 025, 028, 030, 032, 033); all other E09 codes are outer London | Inner London has more roads, more children walking and more collisions, so it is a likely confounder | 495 inner, 535 outer |
| 5 | Grouped `avg_daily_vehicles` into quintiles (five equal-sized groups): 0.1k–8.6k, 8.6k–12.8k, 12.8k–16.2k, 16.3k–22.5k, 22.6k–151.7k vehicles a day | Traffic is heavily right-skewed and collisions are a small count, so a scatter plot overplots and a linear fit is pulled by a few busy roads | 207 / 205 / 207 / 205 / 206 |
| 6 | Compared mean collisions per school (with t-based 95% CIs) instead of medians | Most schools have 0–2 collisions, so medians hide differences | 1,030 |
| 7 | Also compared % of schools with at least one collision (Wilson 95% CIs) | A second view not affected by a few high-count schools | 1,030 |
| 8 | Created `collisions_per_km` = collisions / (`total_road_length_m` / 1000) | Allows for schools with more road within 400m having more chances for collisions | 1,030 |
| 9 | Plotted the traffic distribution on a log scale | The skew squashes most schools into a corner on a linear scale | Chart only |
| 10 | Reported Spearman as well as Pearson correlation | Pearson (r = 0.03) is pulled by the skew; Spearman (r = 0.09) uses ranks | 1,030 |
| 11 | Ran correlation sensitivity checks on schools with a count point within 200m and with traffic counted in at least 3 of 5 years | The traffic figure is often far from the school (median 298m, up to 499m) and estimated rather than counted (62% estimated in 4–5 of 5 years) | 276 and 335 schools |
| 12 | Flagged traffic volume outliers using the 1.5 × IQR method | Identify unusually high or low traffic volumes | 84 flagged (above 37,066 vehicles a day) |
| 13 | Retained flagged outliers | All 84 are on major roads, so they are genuine traffic conditions; they fall in the top quintile and do not affect Spearman | 0 removed |
