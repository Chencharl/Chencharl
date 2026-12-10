<h1 align="center">Chen Yang</h1>
<p align="center"><b>Biostatistics · Applied ML · LC-MS RNA Sequencing · Python / R</b></p>
<p align="center">Biostatistician building analysis infrastructure for LC-MS-based RNA modification sequencing:<br>mass-ladder matching, replicate-level uncertainty quantification, and reproducible publication figures.</p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Chencharl/Chencharl/output/wave-dark.svg" />
  <img src="https://raw.githubusercontent.com/Chencharl/Chencharl/output/wave-light.svg" alt="Chen Yang · The RNA Institute · contributions in the last 12 months" width="100%" />
</picture>
</p>

## Selected work

### ReplicateShift · does measuring more specimens beat more technical repeats?

<table width="100%" cellspacing="0" cellpadding="8" border="0">
<tr>
<td width="44%" valign="top">

**Question.** With a fixed budget of 600 assays, is it better to measure 600 specimens once, 200 three times, or 100 six times?

**Result.** In the simulated pilot, spreading the budget over more specimens gave the lowest error: Brier 0.226–0.230 at one repeat versus 0.252–0.256 at six (noise SD 0.35). A Deep Sets encoder beat the logistic baselines only under high noise with single measurements, by about 0.005 Brier.

**What it is not.** Ten seeds, synthetic data, exploratory. No real-data benefit is claimed.

[Results report](https://github.com/Chencharl/replicateshift/blob/main/results/allocation_v0.2/REPORT.md) · [Repository](https://github.com/Chencharl/replicateshift)

</td>
<td width="56%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Chencharl/Chencharl/main/assets/replicateshift-allocation-dark.svg" />
  <img src="https://raw.githubusercontent.com/Chencharl/Chencharl/main/assets/replicateshift-allocation-light.svg" alt="Brier score by allocation and model under a fixed 600-assay budget" width="100%" />
</picture>

</td>
</tr>
</table>

### RNA Layout Tool · structure figures for tRNA and snRNA

<table width="100%" cellspacing="0" cellpadding="8" border="0">
<tr>
<td colspan="2">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Chencharl/Chencharl/main/assets/trna-human-phe-bubble-dark.svg" />
  <img src="https://raw.githubusercontent.com/Chencharl/Chencharl/main/assets/trna-human-phe-bubble-light.svg" alt="Cloverleaf of human tRNA-Phe, 76 nt, with 17 modified positions, one bubble per base" width="100%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Chencharl/Chencharl/main/assets/snrna-u6-bubble-dark.svg" />
  <img src="https://raw.githubusercontent.com/Chencharl/Chencharl/main/assets/snrna-u6-bubble-light.svg" alt="Human U6 snRNA, 106 nt, on its published secondary-structure diagram, shown in two rows" width="100%" />
</picture>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**What it does.** Lays out cytosolic tRNA sequences as cloverleaf figures. The secondary structure for each gene is taken from its GtRNAdb (tRNAscan-SE) result; the tool draws that structure and does not predict one. snRNAs (U1, U2, U4, U5, U6) and the U8 snoRNA are drawn on their published RNAcentral diagrams.

</td>
<td width="50%" valign="top">

**Output.** Editable SVG, PNG, and figure JSON, with modified positions marked on the figure.

<sub>Figures: human tRNA-Phe (76 nt; GtRNAdb gene, modified positions as listed in MODOMICS) and human U6 snRNA (RNAcentral diagram, shown in two rows). Public reference data, drawn one bubble per base.</sub>

[Try it live](https://rna-layout-tool.vercel.app/) · [Repository](https://github.com/Chencharl/rna-layout-tool)

</td>
</tr>
</table>

## More projects

<table width="100%" cellspacing="0" cellpadding="4" border="0">
<tr>
<td width="50%" valign="top"><a href="https://github.com/Chencharl/psychic-rotary-phone"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Chencharl/Chencharl/output/repo-psychic-rotary-phone-dark.svg" />
  <img src="https://raw.githubusercontent.com/Chencharl/Chencharl/output/repo-psychic-rotary-phone-light.svg" alt="psychic-rotary-phone" width="100%" />
</picture></a></td>
<td width="50%" valign="top"><a href="https://github.com/Chencharl/Trade_bo"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Chencharl/Chencharl/output/repo-Trade_bo-dark.svg" />
  <img src="https://raw.githubusercontent.com/Chencharl/Chencharl/output/repo-Trade_bo-light.svg" alt="Trade_bo" width="100%" />
</picture></a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Chencharl/Research_hunter"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Chencharl/Chencharl/output/repo-Research_hunter-dark.svg" />
  <img src="https://raw.githubusercontent.com/Chencharl/Chencharl/output/repo-Research_hunter-light.svg" alt="Research_hunter" width="100%" />
</picture></a></td>
<td width="50%" valign="top"><a href="https://github.com/Chencharl/cautious-octo-eureka"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Chencharl/Chencharl/output/repo-cautious-octo-eureka-dark.svg" />
  <img src="https://raw.githubusercontent.com/Chencharl/Chencharl/output/repo-cautious-octo-eureka-light.svg" alt="cautious-octo-eureka" width="100%" />
</picture></a></td>
</tr>
</table>

<p align="center"><sub>Also: <a href="https://github.com/Chencharl/vigilant-funicular">vigilant-funicular</a> LoRA on RoBERTa, 94.6% AG News · <a href="https://github.com/Chencharl/congenial-octo-garbanzo">congenial-octo-garbanzo</a> CIFAR-10 ResNet under 5M params · <a href="https://github.com/Chencharl/friendly-waffle">friendly-waffle</a> stroke risk in R · <a href="https://github.com/Chencharl/NYC-Rental-Trends-and-Housing-Litigations">NYC-Rental-Trends-and-Housing-Litigations</a> NYC housing, open data</sub></p>

<p align="center"><b>Stack</b> &nbsp; Python · R · TypeScript · SQL · PyTorch · scikit-learn · pandas · tidyverse · pytest · GitHub Actions · React · LaTeX</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Chencharl/Chencharl/output/contributions-dark.svg" />
  <img src="https://raw.githubusercontent.com/Chencharl/Chencharl/output/contributions-light.svg" alt="Contributions in the last year, public in green and private in grey" width="100%" />
</picture>
