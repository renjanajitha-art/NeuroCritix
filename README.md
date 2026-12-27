# NeuroCritix

Exploratory analysis of EEG complexity and criticality markers in Alzheimer's disease (AD) versus healthy controls (HC).

> **Status: student research prototype. Not a diagnostic or clinical tool.**
> Results are preliminary, come from one small public dataset, and have not been externally validated.

## What this project does

The brain is thought to work close to a "critical" state, balanced between order and disorder. This project asks a simple question: do four measures of how organised the resting EEG signal is differ between people with Alzheimer's disease and healthy controls?

| Marker | What it measures |
|---|---|
| Aperiodic 1/f exponent | How steeply signal power falls as frequency rises |
| DFA exponent | How strongly the signal's amplitude "remembers" its past (long-range correlations) |
| Spectral entropy | How spread out the signal's power is across frequencies |
| Lempel-Ziv complexity | How repetitive or unpredictable the signal's pattern is |

## Data

- Public dataset: OpenNeuro **ds004504** (version v1.0.9), resting-state eyes-closed EEG, CC0 licence. DOI: 10.18112/openneuro.ds004504.v1.0.9
- Participants used: **36 AD and 29 HC** (frontotemporal dementia participants excluded). Mean age 66.4 (AD) and 67.9 (HC); the age difference was not significant (p = 0.38). Sex: AD 24 female / 12 male; HC 11 female / 18 male.
- Data are not included in this repository; the notebook downloads them automatically.
- Dataset reference: Miltiadous, A., Tzimourta, K. D., Afrantou, T., Ioannidis, P., Grigoriadis, N., Tsalikakis, D. G., Angelidis, P., Tsipouras, M. G., Glavas, E., Giannakeas, N., & Tzallas, A. T. (2023). A Dataset of Scalp EEG Recordings of Alzheimer's Disease, Frontotemporal Dementia and Healthy Subjects from Routine EEG. *Data*, 8(6), 95.

## Methods

- Channels: P3, P4, Pz, O1, O2, T5, T6 (markers averaged across channels). Analysed segment: 20-120 s of each recording.
- DFA, spectral entropy and Lempel-Ziv were computed on the 8-30 Hz band; the aperiodic exponent was fitted over 15-40 Hz.
- Group differences: Mann-Whitney U test, with Holm correction across the four markers. AUC with 95% bootstrap confidence interval. AUC is orientation-free: its direction is set from the observed group difference, not from a sign fixed in advance, so it is always at least 0.5 and slightly optimistic.
- Classification: logistic regression (primary, chosen in advance) and random forest (secondary), using 5-fold stratified cross-validation repeated 20 times, with a fixed 0.5 threshold. A permutation test (1000 permutations) tested the logistic regression against chance.

## Results (n = 65)

| Marker | HC (mean ± SD) | AD (mean ± SD) | In AD | p (raw) | p (Holm) | AUC (95% CI) |
|---|---|---|---|---|---|---|
| Aperiodic 1/f exponent (15-40 Hz) | 2.462 ± 0.589 | 1.916 ± 0.577 | lower | 0.0004 | 0.0015 | 0.76 (0.62-0.88) |
| DFA exponent (8-30 Hz envelope) | 1.075 ± 0.065 | 1.020 ± 0.055 | lower | 0.0016 | 0.0049 | 0.73 (0.60-0.85) |
| Spectral entropy (8-30 Hz, normalised) | 0.427 ± 0.048 | 0.463 ± 0.041 | higher | 0.0036 | 0.0072 | 0.71 (0.58-0.83) |
| Lempel-Ziv complexity (8-30 Hz) | 0.280 ± 0.028 | 0.296 ± 0.024 | higher | 0.024 | 0.024 | 0.66 (0.52-0.79) |

After Holm correction, all four markers differ between groups. Effects are moderate, and the confidence intervals are wide.

**Not all four markers survive further checks.** After adjustment for age and sex, and in 23 sex- and age-matched pairs, only the 1/f slope (β) and the DFA exponent stay lower in AD. LZ complexity does not survive adjustment and is reported as exploratory. Spectral entropy stays higher in AD, but mainly in men. See [Adjustment for age and sex](#adjustment-for-age-and-sex) below. These checks were added after the main analysis.

| Classifier (cross-validated) | AUC (95% CI) | Accuracy | Sensitivity | Specificity |
|---|---|---|---|---|
| Logistic regression (primary) | 0.73 (0.60-0.85) | 69% | 79% | 57% |
| Random forest (secondary) | 0.77 (0.68-0.89) | 71% | 80% | 61% |

The logistic regression performed better than chance in a permutation test (p = 0.006). Specificity is modest, so many healthy controls were classified as AD.

### Adjustment for age and sex

These checks were added after the main analysis, on the same 65 recordings.

- **Adjusted model:** logistic regression of group (AD vs HC) on each marker (z-scored), with age and sex as covariates. The value is the odds ratio per 1 SD of the marker. An odds ratio below 1 means lower values in AD.
- **Matched pairs:** each healthy control (in Subject_ID order) is paired without replacement with the unused Alzheimer's subject of the same sex and nearest age. Healthy controls with no unused AD subject of their sex left are not paired. This gives 23 pairs (11 female, 12 male; mean age 67.7 AD vs 68.1 HC). Test: Wilcoxon signed-rank test on the paired differences.
- **By sex:** Mann-Whitney U test within women only (24 AD, 11 HC) and men only (12 AD, 18 HC).

| Marker | Raw p | Adjusted OR per SD (p) | Matched pairs, p (n = 23) | Women only, p | Men only, p |
|---|---|---|---|---|---|
| Aperiodic 1/f slope (β) | 0.0004 | 0.32 (p = 0.003) | 0.048 | 0.14 | 0.0025 |
| DFA exponent | 0.0016 | 0.36 (p = 0.002) | 0.0005 | 0.045 | 0.029 |
| Spectral entropy | 0.0036 | 2.22 (p = 0.013) | 0.011 | 0.17 | 0.026 |
| Lempel-Ziv complexity | 0.024 | 1.74 (p = 0.060) | 0.21 | 0.49 | 0.044 |

Reading the table: the 1/f slope (β) and the DFA exponent hold in every check, but β is borderline in the matched pairs (p = 0.048). Spectral entropy and LZ complexity are driven mainly by men. The AD group has 24 women and the HC group only 11, so the sex imbalance can carry these two markers. These checks use the same data, so they are a robustness check, not independent evidence.

![Markers by group](fig1_markers.png)
![Cross-validated ROC](fig2_roc.png)

## Limitations

- Small sample (n = 65), one dataset, one recording site, no external validation.
- The comparison is between people already diagnosed with Alzheimer's disease and healthy controls. The project makes **no claim about early detection**: there is no MCI or longitudinal data.
- Sex was not balanced between groups (more women in the AD group: 24 AD vs 11 HC). The main tests are not adjusted for age or sex. The adjustment and matched-pair checks are reported under Results; after them, only β and DFA remain clear, entropy is weaker, and LZ is exploratory.
- Analysis settings (channels, frequency bands, time window) were chosen during earlier exploratory versions of this analysis on the same data. This notebook fixes them in advance and reports every result, but the choices were not independent of the data.
- Cross-validation was done on the same 65 participants used to describe the groups; results may be optimistic compared with a truly independent test set.
- The AUC direction (which group has the higher value) was set after looking at the data, not from a test planned in advance. This makes the AUC slightly optimistic. In the next study the marker directions must be fixed from theory in advance.
- Within the AD group alone, none of the markers correlated with MMSE (Aperiodic 1/f exponent rho = 0.03, DFA exponent rho = -0.07, Spectral entropy rho = -0.04, Lempel-Ziv complexity rho = -0.06), so the markers do not track severity in this dataset.

## Preregistration

The plan for the next step, a replication in an independent dataset (CAUEEG), is registered on OSF: https://osf.io/62dnz/ (DOI: 10.17605/OSF.IO/62DNZ). The registration fixes the four markers, the expected directions, the primary tests, the age and sex adjustment, and the exclusion rules before any CAUEEG signal is seen. The preregistration draft (`OSF_PREREGISTRATION.docx`) is attached to the registration. The results in this repository were found before the registration and are labelled exploratory.

## How to reproduce

1. Open `01_NeuroCritix_analysis.ipynb` in Google Colab.
2. Choose **Runtime, then Run all**. The notebook downloads the data, computes the markers and statistics, and saves outputs (the saved copies are in this repository: `features.csv`, `marker_statistics.csv`, `mmse_within_AD.csv`, `adjustment_age_sex.csv`, `results.json` and the two `fig*.png` files).
3. The first cell pins the package versions recorded in `results.json` (Python 3.13.18, mne 1.13.2, antropy 0.2.3, scikit-learn 1.6.1, scipy 1.16.3, numpy 2.4.6). The versions of openneuro-py, openpyxl and statsmodels were not recorded. If Colab asks to restart after the install, restart and run all again.

## AI assistance

The analysis code was written with the help of an AI assistant (Claude) and reviewed by me. I am continuing to learn the methods behind it.

## Citation

To cite this repository, use the "Cite this repository" button on GitHub (see `CITATION.cff`).

## Author

Rejitha Renjan, MSc Zoology, PSGR Krishnammal College for Women, Coimbatore.
