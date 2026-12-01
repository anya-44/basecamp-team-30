# Traffic Counts – Decision Log

## Exploratory Data Analysis

| | Action | Reason | Rows affected |
|---|---|---|---|
| 1 | Excluded schools with missing traffic or collision data | Required for correlation analysis | 642 removed |
| 2 | Flagged traffic volume outliers using the 1.5 × IQR method | Identify unusually high or low traffic volumes | 84 flagged |
| 3 | Provisionally retained flagged outliers | High traffic volumes may represent genuine conditions on major roads | 0 removed |