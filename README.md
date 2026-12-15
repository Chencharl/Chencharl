# RNA research & biostatistics

I'm Chen Yang, a biostatistician at The RNA Institute. I use mass spectrometry to study RNA modifications. I also work with health data and run simulations to study how missing measurements and technical repeats affect an analysis.

[RNA figures](#rna-layout-tool) · [Stroke classification](#stroke-classification) · [Simulation studies](#replicateshift) · [Health dashboard](#access-dashboard)

## [RNA Layout Tool](https://github.com/Chencharl/rna-layout-tool)

When I revise an RNA figure, I often need to change just one label. I built an editor that keeps each nucleotide editable in the exported SVG. These three examples show human reference structures exported from the editor.

| mt-tRNA-Ser(AGY) | 5S rRNA | U1 snRNA |
| :---: | :---: | :---: |
| ![Human mitochondrial tRNA-Ser(AGY)](assets/mt-trna-ser-agy-bubble.svg) | ![Human 5S rRNA](assets/rrna-5s-publication.svg) | ![Human U1 snRNA](assets/snrna-u1-publication.svg) |

[Open the editor](https://rna-layout-tool.vercel.app/) · [Explore the reference layouts](https://github.com/Chencharl/rna-layout-tool/blob/main/docs/layout-guide.md)

## [Stroke classification](https://github.com/Chencharl/stroke-classification)

In a team project, all four classifiers reached about 95% accuracy, yet each scored **zero on F1** for the stroke class before resampling. I worked on SMOTE, random forests and the comparison of [model performance](https://github.com/Chencharl/stroke-classification/blob/cb3dbdf8e499a0965c69ecb168d3544138c9cc1f/model_performance_comparison.pdf).

## [ReplicateShift](https://github.com/Chencharl/replicateshift)

With 600 assays for model development, would you measure 600 specimens once, 200 three times or 100 six times?

I simulated all three designs and compared the models by their Brier scores, where lower is better. At lower noise, each model had its lowest mean Brier score with one measurement per specimen. At higher noise, the two logistic models did slightly better with three repeats.

![Mean Brier scores for three models across two noise levels and three repeat schedules. Lower scores are better.](assets/allocation.svg)

The test set used 300 additional specimens with the same repeat schedule as the training set. That cost another 300, 900 or 1,800 assays, depending on the design.

[Read the comparison](https://github.com/Chencharl/replicateshift/blob/5e4fa654fc097b8558746851c1fc230ba8deb45c/results/allocation_v0.2/REPORT.md) · [Inspect individual runs](https://github.com/Chencharl/replicateshift/blob/5e4fa654fc097b8558746851c1fc230ba8deb45c/results/allocation_v0.2/per_run_metrics.csv) · [Reproduce the pilot](https://github.com/Chencharl/replicateshift)

## [ACCESS Dashboard](https://github.com/Chencharl/access-dashboard)

In a chronic care registry I simulated, 557 enrollments were on track in the December 5, 2026 snapshot. That's **64.9%** of the 858 records classified as on or off track, or **54.6%** of all 1,020 assessable enrollments.

<details>
<summary>What happened to the other 162 records?</summary>

![In the December 5, 2026 simulation, 557 of 858 assessed records were on track (64.9%) compared with 557 of 1,020 assessable enrollments (54.6%).](assets/denominators.svg)

In this simulation, 48 enrollments had missing, invalid or outdated readings, 74 missed a reporting window and 40 were lost to follow-up or opted out. Each enrollment appears in one group. Including them lowers the rate by 10.3 percentage points.

[Scoring rules](https://github.com/Chencharl/access-dashboard/blob/c6103b1b65dfeee8cbdc812b360dbdb19f4808eb/R/03_rules.R) · [Weekly snapshots](https://github.com/Chencharl/access-dashboard/blob/c6103b1b65dfeee8cbdc812b360dbdb19f4808eb/web/public/data/snapshots.json)

</details>

[Try the dashboard](https://access-dashboard-lake.vercel.app/) · [See how I built the registry](https://github.com/Chencharl/access-dashboard)

## Ongoing research

My MPH thesis explored causal mediation in health data. I'm revisiting how the timing and availability of lifestyle measurements affect what the study can tell us.
