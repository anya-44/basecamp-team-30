# Data Cleaning Log — Historical Child Pedestrian Collisions (2012–2019)

## Why we added this dataset

The 2021–2025 collisions came after most of London's 20mph roads and all of the TfL calming survey (2017–18). To ask whether calming was placed where collisions had *already* happened, and to see the trend before and after 2020, we need collisions from before the survey.

- **Reliable:** Department for Transport, STATS19 road casualty statistics. These are the full-history files (1979 to the latest published year), from the same source as the 2021–2025 files.
- **Suitable:** they use the same columns and codes as the last-5-years files, so the same cleaning logic applies unchanged.
- **Size:** 1.0 GB (casualties) and 1.5 GB (collisions). They are read in 1-million-row chunks with `usecols`, never loaded whole, and are listed in `.gitignore`.
- **Gaps:** STATS19 only includes collisions reported to the police. Slight injuries are under-reported. The Metropolitan Police changed its recording system (CRASH) from late 2016, which mainly affects how severity is recorded.

## Cleaning steps

| | Action | Reason | Rows affected |
|---|---|---|---:|
| 1 | Printed column names of both files (`nrows=3`) and mapped them to the names in `clean_collisions.ipynb` | The full-history files already use `collision_index`, so the mapping is the same renaming as before | 0 |
| 2 | Streamed the casualty file in chunks with 6 columns. Kept `collision_year` 2012–2025, `casualty_class == 3`, age 4–11 | Same child pedestrian definition as 2021–2025. 2020–2025 are kept only to check the method | 12,064,067 removed (38,066 kept, all of GB) |
| 3 | Streamed the collision file in chunks. Kept only `collision_index` values from step 2 | Only collisions with a child pedestrian casualty are needed | 9,079,284 removed (37,341 kept) |
| 4 | Dropped collisions with missing easting or northing | They can't be placed on the map (all of GB; years 2015, 2017, 2019 and 2023) | 6 |
| 5 | Kept collisions strictly inside `london_plus_400m.geojson` (EPSG:27700) | Same study area as 2021–2025 | 31,203 |
| 6 | Inner joined casualties to collisions (`validate="many_to_one"`) | Keep only child pedestrian casualties in the study area | 6,256 casualties kept |
| 7 | Checked repeated `collision_index` + `casualty_reference` and year mismatches between files | Each casualty should appear once | 0 |
| 8 | Converted dates (day first) and checked for unparseable dates | Consistent dates for the trend chart | 0 |
| 9 | Grouped by `collision_index` and added `child_casualty_count` | One row per collision, as in the 2021–2025 file | 124 casualty rows merged (111 collisions had 2+ children) |
| 10 | Re-ran the same logic for 2021–2025 and compared with `child_ped_collisions_clean.csv` | Proves the method matches | 0 (1,844 collisions and 1,890 casualties, identical IDs, coordinates and counts) |
| 11 | Sanity check of collisions per year | Expected roughly 300–500 per year | 0 (2012–2019: 464–542, mean 500; 2021–2025: 332–407) |
| 12 | Saved 2012–2019 to `child_ped_collisions_2012_2019_clean.csv` (same columns as the 2021–2025 file plus `collision_year`) | Main output | 4,001 rows |
| 13 | Also saved 2020 to `child_ped_collisions_2020_clean.csv` | Lets the trend chart show every year 2012–2025 | 287 rows |

## Dataset summary

| Stage | Rows |
|---|---:|
| Casualty rows read (1979–latest) | 12,102,133 |
| Collision rows read (1979–latest) | 9,116,625 |
| Child pedestrian casualties 2012–2025, GB | 38,066 |
| Child pedestrian collisions 2012–2025, London + 400m | 6,132 |
| of which 2012–2019 (saved) | 4,001 |
| of which 2020 (saved separately) | 287 |
| of which 2021–2025 (matches existing file) | 1,844 |

## Note

2012, 2013, 2015 and 2017 are slightly above 500 collisions a year (up to 542). None is far outside the expected range, and the gradual fall matches the long-term national decline, so we continued.
