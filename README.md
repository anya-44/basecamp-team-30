# The Deprivation Gap in Child Pedestrian Collisions

## Final research question

**How is neighbourhood deprivation associated with child pedestrian collisions near London primary schools, and does this relationship persist across different road environments?**

## Initial research question

We started by asking **whether road environment factors were associated with child pedestrian collisions near London primary schools**. We looked at speed limit coverage, traffic calming and traffic counts. When the first comparisons gave mixed results, we extended the question to see whether the deprivation gap persisted across different road environments.

Team 30 studied reported child pedestrian collisions around 1,672 London primary schools in 2021–25. The initial calming association weakened once local context was accounted for. The deprivation gradient persisted, and major roads accounted for a disproportionate share of the collision burden.

Start with the [final showcase presentation](presentation/The%20Deprivation%20Gap%20in%20Child%20Pedestrian%20Collisions.pdf). The [main notebook](team30_main.ipynb) shows supporting analysis and the adjusted deprivation result.

## Evidence and reproduction

- [Initial traffic calming](notebooks/visualisation/traffic_calming.ipynb), [20 mph coverage](notebooks/visualisation/speed_limits.ipynb) and [traffic counts](notebooks/visualisation/traffic_counts_v2.ipynb).
- [Follow-up analysis guide](logs/analysis_methods.md). Start here for the four-panel deprivation result, the adjusted estimates and the major-road finding.
- [Cleaning and analysis decisions](logs) and [source data available on GitHub](data).

## AI Use
- Finding datasets
- Refining slides
- Help with coding beyond the material covered in the Project Labs sessions

## Data access and reproduction

We used Ordnance Survey road-link geometry and speed-limit data accessed through Digimap. The educational licence restricts redistribution of the downloaded road data, so we keep those files out of the GitHub repository. We also keep the combined school-level tables local because they include road measures derived from those files. [Digimap’s Ordnance Survey Educational User Licence](https://digimap.edina.ac.uk/help/copyright-and-licensing/ngd_eula/)

Anyone browsing the repository can open the final presentation, view the figures and check the [aggregate tables behind the showcase](data/clean/analysis_results). Rebuilding the spatial joins requires licensed access to the original road data.

### Combined files kept locally

Our local project copies contain these three files in the Git-ignored `data/clean/digimap/` folder. They are listed here so readers can see what each analysis uses.

| Local file | Contents |
|---|---|
| `schools_combined.csv` | Original 400 m combined school and road table, without pupil enrolment. |
| `schools_combined_with_pupils.csv` | The same rows with pupil enrolment joined by school URN. |
| `schools_400m_analysis.csv` | Final 400 m school table with enrolment, deprivation and the rebuilt road measures. |

Smaller-radius tables and exploratory checks are stored in the ignored `data/clean/digimap/data_graveyard/` folder. Use the [combined-data notebook](notebooks/build_school_analysis_tables.ipynb) to rebuild the local tables.
