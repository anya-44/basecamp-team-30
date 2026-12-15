# Road environment and child pedestrian collisions near London primary schools

**Within 400 m of London primary schools, major roads accounted for 44.2% of reported child pedestrian collisions and 16.5% of mapped road length.** The comparison was 40.6% versus 15.0% within 200 m. Major roads include motorways, A roads and B roads. All 561 of the recorded major-road collisions within 400 m were on A or B roads.

The research question stays the same. We tested whether greater major-road share was associated with more collisions at similar total road lengths, and whether the speed-limit and calming associations held after accounting for the other road-environment variables.

![Collision and road-length shares](../notebooks/visualisation/figures/major_road_collision_share.png)

| Collision attribution | 400 m | 200 m |
| --- | ---: | ---: |
| Unique collisions on police-recorded major roads | 561 of 1,269 | 222 of 547 |
| Major versus other road collision counts per km, compared within 2 km cells | 4.26 (3.77–4.81) | 4.23 (3.49–5.12) |
| Nearest mapped road class, same per-km comparison | 3.25 (2.88–3.67) | 2.95 (2.46–3.55) |
| Police records more than 20 m from a junction, same per-km comparison | 2.76 (2.27–3.34) | 2.45 (1.79–3.36) |

Parentheses give 95% confidence intervals. The concentration persisted in both 2021–22 and 2024–25. These are two-period checks using the same mapped network. DfT guidance assigns some ambiguous junction collisions to the priority or higher-class road, which can move the estimate upward. The nearest-road and away-from-junction checks reduced the estimated concentration and kept the same direction. The away-from-junction test retains all mapped road lengths in the denominator. [DfT road coding guidance](https://assets.publishing.service.gov.uk/media/68373908e11dd1e85b0cbb24/STATS20_2024_specification.pdf#page=27)

## Comparing schools with similar surroundings

| Road-environment measure | Adjusted 400 m | Adjusted 200 m |
| --- | ---: | ---: |
| 10 percentage points more major road | 1.12 (1.04–1.21) | 1.14 (1.07–1.22) |
| 10 percentage points more road recorded as 20 mph or lower in the OS snapshot | 1.02 (0.96–1.08) | 0.98 (0.93–1.04) |
| Three more surveyed calming features per road kilometre | 1.04 (0.94–1.14) | 1.01 (0.91–1.12) |

These count ratios use all 1,672 schools and assign each collision to its nearest school within the relevant distance. Each model includes pupil count, neighbourhood child income deprivation, borough, distance to central London, total road length and the other two road measures. The major-road association also appears in the overlapping-buffer models. Adding a nearest-count-point traffic proxy changed little at 400 m on the same 1,030 schools, and the resulting interval includes 1. At 200 m, the association remained positive with that proxy. The nearest count point represents one road and 642 schools lack a count.

The positive calming association weakened with adjustment. A version that allowed overlapping school buffers and estimated the pupil-count coefficient still gave 1.11 (1.02–1.21) at 400 m. Once each collision had one school assignment, the estimate was 1.04 (0.94–1.14). The speed and calming comparisons concern measured road environments. The speed data date to May 2026, and the TfL calming survey dates to 2017–18. Installation timing, pedestrian journeys and complete motor traffic exposure remain unobserved.

![School-level estimates](../notebooks/visualisation/figures/school_comparisons.png)

## How a council could use the finding

Start safety audits with major-road approaches that have repeated child pedestrian collisions. Check where children cross and measure turning speeds, crossing distance and visibility on site before choosing a treatment. The counts are per mapped road kilometre and do not measure the chance of a collision per walking trip.

**Illustration.** Four incidents were recorded on the A10 within 400 m of Bruce Grove Primary School, two in each comparison window, with the school the closest in the dataset to all four. They were 178–230 m from the school location. The school has a School Street on Sperling Road. This example shows why a route review might look beyond the school entrance. The collision records establish proximity and recorded road class rather than which journeys or children were involved. The example was selected using collision history and is descriptive. [School record](https://get-information-schools.service.gov.uk/Establishments/Establishment/Details/131731) · [School Street](https://crossriverpartnership.org/healthy-streets-everyday/initiative/bruce-grove-primary-school-school-street/) · [Active Travel England crossing guidance](https://activetravelengland.gov.uk/planning-active-places/crossings)

## Data and reproduction

- DfT STATS19 police-reported personal injury collisions, 2021–25, joined to the project's child pedestrian subset (ages 4–11). [DfT download and data guide](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data)
- OS NGD road links and indicative speed limits, May 2026. The road-length denominator clips the links to the union of school buffers so overlapping school circles do not multiply road length. Restricted access links are excluded from the principal comparison and included in a separate sensitivity check. Multiple mapped carriageways contribute their individual lengths. Contains OS-derived statistics. © Crown copyright and database rights 2026 Ordnance Survey (100025252). [OS speed layer specification](https://docs.os.uk/osngd/data-structure/transport/rami/average-and-indicative-speed)
- MHCLG English Indices of Deprivation 2025, File 7, matched by 2021 LSOA. IDACI measures the share of local children under 16 in income-deprived families. [Official release](https://www.gov.uk/government/statistics/english-indices-of-deprivation-2025)
- For the network comparison, a grouped binomial model compares collision counts on major and other roads inside the same 2 km cells, allowing for the road-length ratio in each cell. Confidence intervals cluster adjacent cells into fixed 4 km blocks. School-level Poisson models cluster by borough. The school and street analyses use the same underlying collision data and offer different checks on the same pattern.

Run the [major-road notebook](../notebooks/analysis/major_roads.ipynb) after [building the local school-level inputs](../notebooks/build_school_analysis_tables.ipynb). The main comparisons are in [network_comparisons.csv](../data/clean/analysis_results/road_environment/network_comparisons.csv). School models, road-class diagnostics and example locations are stored in the ignored Digimap supporting folder.
