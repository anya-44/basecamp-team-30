# Deprivation, road environment and child pedestrian collisions

**Within 400 m of London primary schools, the most deprived fifth had 3.50 nearby child pedestrian collisions per 1,000 enrolled pupils over 2021–25, compared with 1.09 in the least deprived fifth.** A model using pupil enrolment as the denominator estimated an adjusted ratio of **2.55 (95% CI 1.73–3.75)** at 400 m and **2.62 (1.66–4.12)** at 200 m. A model that estimates how expected collisions scale with school size gave ratios of **2.16** and **2.33**, respectively.

## How to tell the story

We asked whether road environments, including speed limits and traffic calming, were associated with child pedestrian collisions near London primary schools. The initial comparison showed more reported collisions where more calming was mapped. One possible explanation is that authorities prioritised places with previous collision problems. Earlier London research documented this pattern for physically calmed 20 mph zones. The TfL inventory in our study gives survey dates, leaving the installation dates unobserved. We therefore checked whether the collisions and the measured road features were each associated with neighbourhood deprivation. [TfL-commissioned review, Table 3.5](https://content.tfl.gov.uk/review-of-20mph-zones-in-london-boroughs-full-report.pdf#page=22)

![Collisions per 1,000 enrolled pupils by deprivation group](../notebooks/visualisation/figures/06_collisions_per_1000_pupils.png)

Schools are in five similarly sized groups based on neighbourhood IDACI, with 332–337 schools per group. IDACI describes the small area containing a school. The reported collision count is assigned to the nearest school within each radius, so overlapping buffers cannot double-count a collision. There were 1,269 unique collisions at 400 m and 547 at 200 m, involving pedestrians aged 4–11. The chart divides total nearby collisions by total January 2026 enrolment in each group and multiplies by 1,000. The records do not identify which school the children attended. The [per-100-school-areas chart](../notebooks/visualisation/figures/01_collisions_by_deprivation.png) separately shows the observed collision burden around an average school location. [DfT collision data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data) · [MHCLG IDACI data, File 7](https://www.gov.uk/government/statistics/english-indices-of-deprivation-2025)

![Adjusted deprivation comparisons](../notebooks/visualisation/figures/02_deprivation_with_similar_road_conditions.png)

At 400 m the most-versus-least deprived ratio changed from **2.20 to 2.16** when both calming density and 20 mph coverage were added to the model with pupil count, borough, centrality, total road length and major-road share. At 200 m it stayed at about **2.33**. These are comparisons holding the measured factors fixed in a Poisson model. Confidence intervals cluster by borough. The middle groups have more uncertainty and the adjusted estimates do not rise at every step. A model using the deprivation score continuously estimated about **15% more expected collisions per 10-point higher IDACI** at 400 m and **16%** at 200 m. Adding a traffic-volume proxy on the 1,030 schools with available counts left estimates of **14%** and **15%** respectively.

The [grouped comparison](../notebooks/visualisation/figures/04_deprivation_within_provision_groups.png) shows the observed counts inside four broad combinations of the two road measures. In all four at 400 m, the most deprived fifth had a higher observed count per 100 schools than the least deprived fifth. Each cell shows its own sample size, starting at 22 schools. These broad groups retain other differences in location, roads and exposure. Use the adjusted graph for the main inference.

## Did more deprived school areas have less provision?

![Measured provision by deprivation](../notebooks/visualisation/figures/03_deprivation_and_road_safety_provision.png)

Within 400 m, the most and least deprived groups had **5.55 versus 2.74 surveyed calming features per road kilometre**, and **84.7% versus 61.3%** of measured road length at 20 mph or lower. Pooled provision figures use school-buffer road length, so a road can contribute to more than one school area. After accounting for borough, road mix, road length and centrality, a 10-point higher IDACI was associated with **3.6% more surveyed calming per road km** (95% CI 1.3%–5.9% more) and **0.34 percentage points more 20 mph coverage** (95% CI −0.31 to +0.99). The 20 mph difference shrank substantially after accounting for these factors. Historical work found that physically calmed 20 mph zones were increasingly targeted at high-collision places, which were more likely to be deprived. [TfL inequalities study](https://content.tfl.gov.uk/the-effect-of-20-mph-zones-on-inequalities-in-road-casualties-in-london.pdf#page=53)

![Speed coverage by road class and deprivation](../notebooks/visualisation/figures/05_speed_coverage_by_road_class.png)

The supplementary road-class check points to a more specific question. Among schools with major roads within 400 m, a 10-point higher IDACI corresponded to **1.77 percentage points lower 20 mph coverage on those roads** after accounting for borough and road context (95% CI −2.99 to −0.56). At 200 m the estimate was **−1.33 points** (95% CI −2.65 to approximately zero). London-wide major-road estimates were uncertain. Restricting major roads to A roads alone gave smaller negative estimates with intervals spanning zero at both distances. This check is exploratory and suitable for targeting further audits. The OS speed limits represent a May 2026 snapshot, and the calming features come from a TfL survey in 2017–18. [OS speed specification](https://docs.os.uk/osngd/data-structure/transport/rami/average-and-indicative-speed)

## Finding and recommendation

> The most deprived school areas had about 2.5 times the expected number of nearby child pedestrian collisions per 1,000 enrolled pupils after accounting for measured road layout, calming and 20 mph coverage.

> Councils and TfL should prioritise crossing audits on major-road approaches where deprivation and repeated child pedestrian collisions coincide. Check where children cross, sightlines and observed vehicle speeds, then use those findings to choose treatments.

Walking journeys, complete traffic exposure and installation timing remain unmeasured. These comparisons identify where collision burden has been higher and where a site review could help. [Active Travel England crossing guidance](https://activetravelengland.gov.uk/planning-active-places/crossings)

## Reproduction

Run the [deprivation notebook](../notebooks/analysis/deprivation_group_comparison.ipynb) after [building the local school-level inputs](../notebooks/build_school_analysis_tables.ipynb). The showcase tables include [group totals](../data/clean/analysis_results/deprivation/group_summary.csv), [enrolment-offset models](../data/clean/analysis_results/deprivation/pupil_rate_models.csv) and [the four-panel chart values](../data/clean/analysis_results/deprivation/07_deprivation_by_calming_and_speed.csv). The notebook saves the remaining diagnostics under the ignored `data/clean/digimap/data_graveyard/analysis_results/` folder. The citywide group charts use 4,000 borough bootstrap samples. Speed-coverage models are road-length-weighted regressions with borough-clustered confidence intervals. Major roads comprise motorways, A roads and B roads. Contains OS-derived statistics. © Crown copyright and database rights 2026 Ordnance Survey (100025252).
