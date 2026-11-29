# Data Cleaning Log — London Road Collisions

why chose this dataset

## Cleaning steps

| | Action | Reason | Rows affected |
|---|---|---|---:|
| 1 | Renamed coordinate, borough, age and severity columns | Use shorter, consistent column names across datasets | 0 |
| 2 | Checked collision records for duplicate rows | Each collision should be recorded once | 0 |
| 3 | Kept only collisions within Greater London plus 400m using British National Grid (EPSG:27700) | The 400m margin includes collisions near schools close to London's boundary | 401,454 |
| 4 | Kept only pedestrian casualties (`casualty_class = 3`) aged 4–11 inclusive | Focus on children of primary school age | 641,654 |
| 5 | Inner joined filtered casualties and collisions on `collision_index` | Keep only child pedestrian casualties within the study area | 9,277 |
| 6 | Converted dates to datetime format | Enable consistent date handling and temporal analysis | 1,890 |
| 7 | Checked for missing or unparseable dates | Ensure records have valid dates | 0 |
| 8 | Checked for repeated combinations of `collision_index` and `casualty_reference` | Each individual casualty should be recorded once | 0 |
| 9 | Retained only relevant columns | Exclude attributes unnecessary for the analysis | 0 |
| 10 | Replaced numeric severity codes with fatal, serious and light | Make injury severity easier to interpret | 1,890 |
| 11 | Checked selected columns for numeric values of `-1` | Identify missing or unknown values | 0 |
| 12 | Checked easting and northing for missing values | Each collision needs valid coordinates for spatial analysis | 0 |
| 13 | Retained `casualty_reference` in the selected columns | Preserve unique casualty identification | 0 |
| 14 | Checked repeated collision IDs for consistent dates, times, coordinates and borough codes | Ensure records belonging to the same collision can be grouped safely | 0 |
| 15 | Grouped records by `collision_index` and added `child_casualty_count` | Count each collision once while preserving the number of child pedestrian casualties | 46 |
| 16 | Exported separate casualty-level and collision-level datasets | Support collision-level analysis while preserving individual casualty information | 0 |

## Dataset summary

| Stage | Rows |
|---|---:|
| Original collision dataset | 513,801 |
| Original casualty dataset | 652,821 |
| Filtered child pedestrian casualties | 11,167 |
| Child pedestrian casualties within study area | 1,890 |
| Unique child pedestrian collisions | 1,844 |
