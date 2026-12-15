# Follow-up analysis

This guide links to the code and evidence behind the deprivation and major-road findings in the [showcase slides](../presentation/The%20Deprivation%20Gap%20in%20Child%20Pedestrian%20Collisions.pdf). The saved figures and summary tables can be opened directly.

## Evidence behind the pitch

| Finding | Start here |
|---|---|
| The initial calming association changed across specifications and buffer sizes. | [Calming sensitivity notebook](../notebooks/analysis/traffic_calming_like_for_like.ipynb), [model comparisons](../data/clean/analysis_results/calming/headline_comparisons.csv) |
| Collision rates generally rose with deprivation within broad traffic-calming bands. | [Grouped comparison notebook](../notebooks/analysis/deprivation_group_comparison.ipynb), [heatmap](../notebooks/visualisation/figures/06_grouped_rates.png) and values for [400 m](../data/clean/analysis_results/grouped/presentation_table_400m.csv) and [200 m](../data/clean/analysis_results/grouped/presentation_table_200m.csv) |
| At 400 m, the most and least deprived fifths recorded 3.50 and 1.09 collisions per 1,000 enrolled pupils. | [Deprivation figure](../notebooks/visualisation/figures/06_collisions_per_1000_pupils.png), [group totals](../data/clean/analysis_results/deprivation/group_summary.csv) and [separate adjusted rate ratios](../data/clean/analysis_results/deprivation/pupil_rate_models.csv) |
| Across the four combinations of lower or higher calming and 20 mph coverage, the most deprived fifth had roughly two to four times the collision rate of the least deprived fifth. | [Four-panel showcase figure](../notebooks/visualisation/figures/07_deprivation_by_calming_and_speed.png) and [values behind the bars and trend lines](../data/clean/analysis_results/deprivation/07_deprivation_by_calming_and_speed.csv) |
| Major roads accounted for 44.2% of nearby collisions and 16.5% of mapped road length within 400 m. | [Major-road figure](../notebooks/visualisation/figures/major_road_collision_share.png), [road-class comparisons](../data/clean/analysis_results/road_environment/network_comparisons.csv) |

The grouped tables show observed rates. The adjusted Poisson model separately accounts for borough, road layout, calming and 20 mph coverage, with pupil enrolment as the offset. The numerator records nearby collisions, and enrolment accounts for school size. The study did not measure walking trips or determine which road changes would reduce collisions.

The [deprivation methods](deprivation_analysis.md) and [major-road methods](major_road_analysis.md) define the units and assumptions for each result.

## Reproducing the analysis locally

Use the project Python environment and [analysis dependencies](../notebooks/analysis/analysis_requirements.txt). The spatial preparation step requires the licensed road layer and combined school-level inputs in the repository’s ignored `data/clean/digimap/` folder. The [IDACI source file](../data/raw/imd2025.csv) provides the deprivation measures. [Input provenance and checks](../data/clean/analysis_results/calming/provenance.json)

| Notebook | What it does |
|---|---|
| [Build the combined school analysis tables](../notebooks/build_school_analysis_tables.ipynb) | Joins schools and neighbourhood deprivation and measures collisions, calming and road coverage in each buffer. Run first to rebuild the local school-level inputs. |
| [Traffic calming near comparable schools](../notebooks/analysis/traffic_calming_like_for_like.ipynb) | Tests how the calming association changes with adjustment and alternative count models. It also draws the traffic and calming charts. |
| [Deprivation and child pedestrian collisions](../notebooks/analysis/deprivation_group_comparison.ipynb) | Calculates the grouped and adjusted deprivation results and draws the heatmap, the citywide comparison and the four-panel chart. |
| [Child pedestrian collisions on major roads](../notebooks/analysis/major_roads.ipynb) | Calculates major roads’ shares of collisions and mapped road length and draws the comparison. |

The three combined school-level tables stay in the ignored Digimap folder. Smaller-radius tables and exploratory results are saved in its `data_graveyard/` subfolder.
