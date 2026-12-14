# Biostatistics & health data science

I'm Chen Yang, a biostatistician at The RNA Institute. I work on RNA modification sequencing by mass spectrometry. My research interests include causal inference and the design of studies where measurements are missing or repeated.

**Focus** &nbsp; [Causal inference](#causal-mediation-analysis) · [Health data](#health-data) · [Simulation studies](#simulation-studies) · [RNA research](#rna-research)

## Causal Mediation Analysis

My thesis looked at how an exposure might affect an outcome through several possible pathways. I worked with behavioral data in the All of Us Researcher Workbench, where I had many candidate mediators and missing values across different types of variables.

I used multiple imputation to handle missing values and PPLS to fit a high-dimensional mediation model. Bootstrap confidence intervals gave me a measure of sampling uncertainty. I also checked how sensitive the estimates were to unmeasured confounding.

<img width="100%" src="assets/mediation-paths.png" alt="Conceptual model showing a direct path from exposure to outcome and possible indirect paths through candidate mediators.">

<sub>These are hypothesized paths. The public repository describes the methods only. It contains no participant data or study estimates.</sub>

[Thesis methods](https://github.com/Chencharl/psychic-rotary-phone) · [All of Us Research Hub](https://www.researchallofus.org/)

## Health data

### ACCESS and the choice of denominator

In a simulated chronic care registry I built, 557 enrollments met all the targets. That's **64.9%** of the 858 complete records. Keeping all 1,020 scored enrollments in the denominator brings the rate down to **54.6%**.

<img width="100%" src="assets/access-denominators.png" alt="Synthetic ACCESS snapshot on December 5, 2026. The rate is 557 of 858 complete records versus 557 of 1,020 scored records.">

<details>
<summary>Where the additional 162 records came from</summary>

In the December 5, 2026 simulation snapshot, 48 enrollments had gaps in the data, 74 missed a reporting window and 40 were lost to follow-up or opted out. The scoring rules assign each enrollment to one category. Including these records accounts for the entire 10.3 percentage point difference.

I changed measurement frequency and submission checks in the simulation starting October 1. Those changes are built into the data generator.

[Simulation code](https://github.com/Chencharl/access-dashboard/blob/c6103b1b65dfeee8cbdc812b360dbdb19f4808eb/R/01_simulate.R) · [Scoring rules](https://github.com/Chencharl/access-dashboard/blob/c6103b1b65dfeee8cbdc812b360dbdb19f4808eb/R/03_rules.R) · [Weekly snapshots](https://github.com/Chencharl/access-dashboard/blob/c6103b1b65dfeee8cbdc812b360dbdb19f4808eb/web/public/data/snapshots.json)

</details>

I wrote the R pipeline to standardize dates and units and check when each measurement was due. SQL queries turn missed deadlines and missing readings into a follow-up list.

[Open the dashboard](https://access-dashboard-lake.vercel.app/) · [R pipeline](https://github.com/Chencharl/access-dashboard/tree/main/R) · [SQL queries](https://github.com/Chencharl/access-dashboard/tree/main/sql)

### Stroke classification

About 5% of records in the public dataset we used carried a stroke label. My part of this team project was to resample the minority class with SMOTE, fit random forests and compare the models using AUC, F1 and accuracy.

[Model comparison](https://github.com/Chencharl/friendly-waffle/blob/main/model_performance_comparison.pdf) · [Project and author roles](https://github.com/Chencharl/friendly-waffle)

## Simulation studies

### ReplicateShift

Given 600 measurements for model development, would you measure 600 specimens once, 200 three times or 100 six times?

I simulated independent specimens, added Gaussian noise to each measurement and compared two logistic models with Deep Sets. At the lower noise level, all three had their lowest mean Brier score when each specimen was measured once. At higher noise, the answer depended on the model. Deep Sets had no consistent advantage over the logistic models.

<img width="100%" src="assets/replicateshift-brier.png" alt="Mean Brier scores for three models at two noise levels and three allocations. The estimates are in the table below.">

<sub>Exploratory simulation, 180 model runs. Points show means ± 1 Monte Carlo standard error across 10 seeds. Lower Brier scores indicate better probability predictions.</sub>

<details>
<summary>Study design, test costs and all 18 estimates</summary>

Training, validation, calibration and testing used separate specimens. Both logistic models included feature interactions. I used split conformal prediction to construct prediction sets.

I kept the repeat schedule the same for development and testing within each design. The 300 independent test specimens therefore cost another 300, 900 or 1,800 measurements. The designs differ in how much information is available at prediction time as well as during training.

| Noise SD | Allocation | Model | Brier ± MCSE |
| ---: | ---: | --- | ---: |
| 0.35 | 600 × 1 | Deep Sets | 0.230 ± 0.005 |
| 0.35 | 600 × 1 | Logistic, mean | 0.226 ± 0.008 |
| 0.35 | 600 × 1 | Logistic, mean + SD | 0.226 ± 0.007 |
| 0.35 | 200 × 3 | Deep Sets | 0.248 ± 0.005 |
| 0.35 | 200 × 3 | Logistic, mean | 0.247 ± 0.002 |
| 0.35 | 200 × 3 | Logistic, mean + SD | 0.246 ± 0.001 |
| 0.35 | 100 × 6 | Deep Sets | 0.256 ± 0.006 |
| 0.35 | 100 × 6 | Logistic, mean | 0.255 ± 0.008 |
| 0.35 | 100 × 6 | Logistic, mean + SD | 0.252 ± 0.004 |
| 1 | 600 × 1 | Deep Sets | 0.247 ± 0.002 |
| 1 | 600 × 1 | Logistic, mean | 0.252 ± 0.003 |
| 1 | 600 × 1 | Logistic, mean + SD | 0.252 ± 0.004 |
| 1 | 200 × 3 | Deep Sets | 0.250 ± 0.005 |
| 1 | 200 × 3 | Logistic, mean | 0.250 ± 0.002 |
| 1 | 200 × 3 | Logistic, mean + SD | 0.248 ± 0.001 |
| 1 | 100 × 6 | Deep Sets | 0.262 ± 0.008 |
| 1 | 100 × 6 | Logistic, mean | 0.250 ± 0.003 |
| 1 | 100 × 6 | Logistic, mean + SD | 0.252 ± 0.004 |

</details>

[Results](https://github.com/Chencharl/replicateshift/blob/5e4fa654fc097b8558746851c1fc230ba8deb45c/results/allocation_v0.2/REPORT.md) · [Run-level data](https://github.com/Chencharl/replicateshift/blob/5e4fa654fc097b8558746851c1fc230ba8deb45c/results/allocation_v0.2/per_run_metrics.csv) · [Reproduce the study](https://github.com/Chencharl/replicateshift#use-the-toolkit)

<details>
<summary>Other simulations</summary>

- [Card game probabilities](https://github.com/Chencharl/Python-simulates-the-process-of-Make-A-wish-studio-games) estimates how often each character gets a match across repeated trials.
- In [TradeBo](https://github.com/Chencharl/Trade_bo), I compared simulated trades with buying and holding. I tracked how much a sale saved during a decline and how much of the recovery it missed.

</details>

## RNA research

I match mass ladders in LC–MS data and study how measurements vary across replicates. When I draw a modified RNA, I want to be able to check each label against the reference structure and still edit individual bases in the final figure.

I built [RNA Layout Tool](https://github.com/Chencharl/rna-layout-tool) for that part of the work. It uses reference or user-supplied base pairs and exports each nucleotide as editable SVG text.

<table>
<tr>
<td width="33%" align="center"><a href="https://raw.githubusercontent.com/Chencharl/rna-layout-tool/47f707371362ff48c8f23563c6298783f4c6461e/docs/trna-human-phe-bubble.svg"><img src="https://raw.githubusercontent.com/Chencharl/rna-layout-tool/47f707371362ff48c8f23563c6298783f4c6461e/docs/trna-human-phe-bubble.svg" width="100%" alt="Human tRNA-Phe, 76 nt"></a><br><sub>tRNA-Phe, 76 nt</sub></td>
<td width="33%" align="center"><a href="https://raw.githubusercontent.com/Chencharl/rna-layout-tool/47f707371362ff48c8f23563c6298783f4c6461e/docs/rrna-5_8s-bubble.svg"><img src="https://raw.githubusercontent.com/Chencharl/rna-layout-tool/47f707371362ff48c8f23563c6298783f4c6461e/docs/rrna-5_8s-bubble.svg" width="100%" alt="Human 5.8S rRNA, 153 nt"></a><br><sub>5.8S rRNA, 153 nt</sub></td>
<td width="33%" align="center"><a href="https://raw.githubusercontent.com/Chencharl/rna-layout-tool/47f707371362ff48c8f23563c6298783f4c6461e/docs/snrna-u1-bubble.svg"><img src="https://raw.githubusercontent.com/Chencharl/rna-layout-tool/47f707371362ff48c8f23563c6298783f4c6461e/docs/snrna-u1-bubble.svg" width="100%" alt="Human U1 snRNA, 164 nt"></a><br><sub>U1 snRNA, 164 nt</sub></td>
</tr>
</table>

<sub>Human RNA reference structures. The modification labels on tRNA-Phe come from MODOMICS.</sub>

[Open the editor](https://rna-layout-tool.vercel.app/) · [Structure sources](https://github.com/Chencharl/rna-layout-tool#where-each-figure-comes-from)

---

[Research Hunter](https://github.com/Chencharl/Research_hunter) · [All public repositories](https://github.com/Chencharl?tab=repositories&type=public)
