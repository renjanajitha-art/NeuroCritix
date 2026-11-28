# NeuroCritix

Exploratory analysis of EEG complexity and criticality markers in Alzheimer's disease (AD) versus healthy controls (HC).

> **Status: student research prototype. Not a diagnostic or clinical tool.**
> Results are preliminary, come from one small public dataset, and have not been externally validated.

## Aim

To test whether simple measures of signal organisation ("criticality" and complexity) computed from resting-state EEG differ between people with Alzheimer's disease and healthy controls. The project is motivated by the idea that the brain operates near a critical point and that neurodegeneration may disturb this (negentropy / criticality framework).

## Data

- Public dataset: OpenNeuro **ds004504** (resting-state, eyes-closed EEG; AD, frontotemporal dementia and healthy participants).
- This project uses **36 AD and 29 HC** participants (FTD excluded). Group mean ages: 66.4 (AD) and 67.9 (HC).
- Data is not included in this repository. Please cite the original dataset authors (see the OpenNeuro page for the exact reference).
- Data: Miltiadous, A., Tzimourta, K. D., Afrantou, T., Ioannidis, P., Grigoriadis, N., Tsalikakis, D. G., Angelidis, P., Tsipouras, M. G., Glavas, E., Giannakeas, N., & Tzallas, A. T. (2023). A Dataset of Scalp EEG Recordings of Alzheimer's Disease, Frontotemporal Dementia and Healthy Subjects from Routine EEG. Data, 8(6), 95. OpenNeuro dataset ds004504 (CC0 license).**

## Methods (summary)

- Channels: posterior/temporal (P3, P4, Pz, O1, O2, T5, T6).
- Four markers per participant, averaged across channels:
  - DFA exponent of the 8-30 Hz amplitude envelope
  - Normalised spectral entropy (8-30 Hz)
  - Lempel-Ziv complexity (8-30 Hz, median-binarised)
  - Aperiodic 1/f slope (15-40 Hz)
- Group comparison: Mann-Whitney U test. Discrimination: ROC-AUC, plus logistic regression, RBF-SVM and random forest with 5-fold stratified cross-validation.

## Results (n = 65)

| Marker | AD mean | HC mean | p (Mann-Whitney) | AUC |
|---|---|---|---|---|
| Aperiodic 1/f slope | 1.916 | 2.462 | 0.0004 | 0.759 |
| DFA (envelope) | 1.020 | 1.075 | 0.0016 | 0.729 |
| Spectral entropy | 0.463 | 0.427 | 0.0036 | 0.712 |
| Lempel-Ziv complexity | 0.296 | 0.280 | 0.024 | 0.664 |

- Cross-validated AUCs for combined markers: logistic regression 0.764, RBF-SVM 0.767, random forest 0.802.
- With a Bonferroni correction for four tests (alpha = 0.0125), the Lempel-Ziv difference is not significant.
- Note that in this dataset DFA and the 1/f slope are **lower** in AD, and Lempel-Ziv and spectral entropy are slightly **higher** in AD.

## Limitations

- Small sample (n = 65), single dataset, single recording site, no external validation.
- Comparison is between already-diagnosed AD and healthy controls. The project makes **no claim about early detection** (no MCI or longitudinal data).
- Analysis settings (frequency bands, time windows, channels) were adjusted across notebooks, which can inflate results.
- Correlation of DFA with MMSE is driven by the group split (all controls score 30); within the AD group alone it is near zero (Spearman rho = -0.07, p = 0.69).
- Model selection and cross-validation were done on the same 65 participants, so reported AUCs are likely optimistic.

## AI assistance

The analysis code was written with the help of an AI assistant (Claude) and then reviewed by me. I am continuing to learn the methods behind it.

## Repository contents

- `Neurocritix.ipynb`: main analysis (feature extraction, statistics, classifiers)
- `Untitled.ipynb`: exploratory extension with additional features (to be renamed/cleaned)
- `NeuroCritix_Full65_Validated.xlsx`: extracted features per participant
- `NeuroCritix-App-Overview.docx`: concept description for a *simulated* demo app (illustrative values only, not real results)

## Author

Rejitha, MSc Zoology, PSGR Krishnammal College for Women, Coimbatore.
