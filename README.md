Verification of IHME Global Burden of Disease metricss for Cameroon using R

Descriptive analysis of published GBD estimates: HIV/AIDS in Cameroon, 1990–2023.

An independent exercise in reading, checking, and visualizing published estimates from the Global Burden of Disease (GBD) study, using R.

**Author:** Tete Yvon Dolingo
**Tools:** R (R Studio), `readr`, `dplyr`, `tidyr`, `ggplot2`
**Data:** IHME GBD Results Tool, GBD 2023 (downloaded on 9th Dec 2026)

## What this is, and what it is not

This repository analyses estimates that the Institute for Health Metrics and Evaluation (IHME) has already produced and published. It reads them, checks their internal consistency, and plots them.

It does NOT produce new burden estimates, replicate GBD modelling, or process raw input data. All values and 95% uncertainty intervals (UIs) are IHME's.

## Question

How has the burden of HIV/AIDS in Cameroon changed over time, and is it driven by premature death (years of life lost, YLLs) or by living with disease (years lived with disability, YLDs)?

## Data

Downloaded from the IHME GBD Results Tool with these selections:

| Setting | Selection |
| Context | Cause |
| Cause | HIV/AIDS |
| Location | Cameroon |
| Measures | Deaths, DALYs, YLLs, YLDs (also Prevalence and Incidence, not analysed here) |
| Metric | Number and Rate |
| Age | All ages and Age-standardized |
| Sex | Both |
| Years | 1990–2023 |

**The raw data file is not included in this repository.** IHME data are subject to IHME's terms of use, so please download your own copy from the [GBD Results Tool (vizhub.healthdata.org/gbd-results/]using the settings above, and place the CSV in a folder called `gbd_data/`.

**Citation:** Global Burden of Disease Data Tools and Practice. Global Burden of Disease Data Visuals (GBD Results 1990 to 2023). Seattle, United States: Institute for Health Metrics and Evaluation (IHME), 2025. Available from: https://vizhub.healthdata.org/gbd-results/ (accessed 9 December 2026).

## Files

| File | Description |
| `gbd_results_exercise.R` | The full R script |
| `fig_yll_share.png` | Figure 1: share of DALYs from premature death (YLLs), 1990–2023 |
| `fig_asr_dalys.png` | Figure 2: age-standardized DALY rate with 95% UI, 1990–2023 |
| `GBD_Analysis_Summary.pdf` | One-page summary of the analysis |

## Methods

1. Loaded the downloaded CSV and inspected the columns, measures, metrics, age groups, causes, and locations.
2. Created short names for the measures (Deaths, DALYs, YLLs, YLDs).
3. **Consistency check:** for the "Number" metric, all ages, both sexes, verified that DALYs = YLLs + YLDs in every year.
4. Calculated the YLL share of DALYs: 100 × YLLs / DALYs.
5. Plotted the age-standardized DALY rate (per 100,000) with IHME's lower and upper bounds as a shaded band.

Estimates are used exactly as published. No confidence or uncertainty intervals were calculated by me.

## Results

- **Consistency:** DALYs equaled YLLs plus YLDs in all 34 years (differences at floating-point precision).
- **Source of burden:** premature death accounted for more than 93% of DALYs in every year: 93.7% in 1990, a peak of 97.3% in 2002–2003, and 93.1% in 2023.
- **Absolute DALYs:** about 120,000 in 1990, rising to a peak of about 2.62 million in 2003, then falling to about 1.31 million in 2023.
- **Age-standardized DALY rate (per 100,000):** 1,314 (95% UI 620–2,705) in 1990; a peak of 18,928 per 100,000(95% UI 16,531-21,464) in 2003; and 4,779 (95% UI 3,371–6,473) in 2023.
- The 1990 and 2023 intervals do not overlap, so the 2023 rate remains above its 1990 level despite the decline from the peak.

[Share of DALYs from premature death](fig_yll_share.png)

[Age-standardized DALY rate](fig_asr_dalys.png)

[GBD_Analysis_Summary.pdf](GBD_Analysis_Summary.pdf)

Full annotated analysis: https://teteyvon.github.io/Cameroon-gbd-analysis/

## Notes and limitations

- Age-standardized rates remove the effect of population size and age structure, which is why they differ from the absolute counts.
- The uncertainty interval is widest around the peak; relative to the estimate, it is widest in the early 1990s
- This is a descriptive analysis. It does not explain the causes of the trends, and it should not be read as evidence of the effect of any intervention.
- Results depend on the GBD round used (GBD 2023). Estimates from other rounds may differ.

## How to reproduce

1. Download the data with the settings above and save the CSV in `gbd_data/`.
2. Open `gbd_results_exercise.R` in R Studio.
3. Check that `my_cause` is set to `"HIV/AIDS"` and `my_location` to `"Cameroon"`, matching the spelling in your file.
4. Run the script from top to bottom.

## Contact
Tete Yvon Dolingo, tetedolingo@gmail.com
