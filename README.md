# DSL 2026 – Early Sepsis Detection from EHR

Machine-learning pipeline for **early detection of sepsis** from ICU electronic health records (EHR), built on the MIMIC-IV dataset. The work focuses on transforming raw, high-frequency ICU data into a clean, temporally aligned dataset and training/evaluating predictive models with clinically tuned decision thresholds.

## Motivation

Sepsis is a life-threatening organ dysfunction caused by a dysregulated host response to infection. Early recognition is critical, yet ICU data is noisy, irregularly sampled, and high-dimensional. This project applies data-science and machine-learning techniques to EHR streams to enable reliable **early** prediction of sepsis, supporting clinical decision-making.

## What the notebook does

`CSE620_Project_AU2544006.ipynb` implements the full pipeline:

1. **Environment setup** and library imports.
2. **Data loading & first look** — MIMIC-IV ICU tables.
3. **Data quality audit** — missingness, duplicates, ranges.
4. **EDA** — distributions, class balance, temporal patterns.
5. **Data cleaning** — imputation, outlier handling, alignment.
6. **Feature engineering** — vitals/labs aggregation, rolling windows, sepsis labels.
7. **Preprocessing pipeline** — scaling, encoding, train/test split.
8. **Class imbalance handling** — SMOTE / resampling.
9. **Model training** — multiple classifiers.
10. **Evaluation & comparison** — ROC-AUC, PR-AUC, F1, Brier score.
11. **Threshold tuning** — clinical optimization (F2, β=2, minimizing false negatives).
12. **Final summary** — leaderboard and key findings.

Models are evaluated with cross-validation stability checks and SHAP-based feature importance (dependence plots).

## Project structure

```
.
├── CSE620_PR3_AU2544006.pdf         # Slide deck (slides only, no notes)
├── latex/
│   └── CSE620_PR3_AU2544006.tex     # Beamer source (notes version commented out)
├── CSE620_Project_AU2544006.ipynb   # Full pipeline notebook
├── data/
│   └── README.md                    # How to access MIMIC-IV (data not included)
├── README.md
└── .gitignore
```

## Dataset

The raw data (**MIMIC-IV**) is **not** included in this repository due to licensing and size. See [`data/README.md`](data/README.md) for credentialing, download, and local layout instructions.

## Running

```bash
pip install pandas numpy scikit-learn imbalanced-learn shap matplotlib seaborn jupyter
jupyter notebook CSE620_Project_AU2544006.ipynb
```

Update the data paths in the notebook's data-loading cell to point to your local MIMIC-IV extraction.

## Results (high level)

The notebook trains and compares several models, reporting ROC-AUC, PR-AUC, F1, and Brier score, then selects the best model and tunes its decision threshold to maximize F2 (β=2) for clinical sensitivity. See the notebook's final leaderboard cell for exact numbers.

## Presentation

The `latex/` folder contains the Beamer presentation source (`CSE620_PR3_AU2544006.tex`) and the compiled slide deck is available at the repository root as `CSE620_PR3_AU2544006.pdf` (slides only, speaker notes removed).

To rebuild:

```bash
cd latex
pdflatex CSE620_PR3_AU2544006.tex
```