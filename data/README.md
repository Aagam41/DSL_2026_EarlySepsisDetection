# Data

This project uses the **MIMIC-IV** (Medical Information Mart for Intensive Care IV) ICU dataset, which is **not included** in this repository due to licensing and size restrictions.

## How to access MIMIC-IV

1. Complete the required training:
   - CITI Program "Data or Specimens Only Research" (for MIMIC).
   - PhysioNet credentialing: https://physionet.org/
2. Request access to MIMIC-IV on PhysioNet: https://physionet.org/content/mimiciv/
3. After approval, download the ICU module tables (e.g. `icustays`, `chartevents`, `labevents`, `inputevents`, `outputevents`, `procedureevents`, `prescriptions`, `microbiologyevents`, `diagnoses_icd`, etc.).

## Expected local layout

Place the extracted MIMIC-IV files under `data/mimic-iv/` (ignored by git), for example:

```
data/
└── mimic-iv/
    ├── hosp/
    └── icu/
```

The notebook `CSE620_Project_AU2544006.ipynb` expects paths configured in its "Data Loading" cell — update those paths to point to your local MIMIC-IV extraction.

## Derived dataset

A small derived/processed sample (`mimiciv_icu_5000.csv`) was used during experimentation and is intentionally excluded from the repository. Regenerate it by running the cleaning/feature-engineering cells in the notebook.

## License

MIMIC-IV is governed by the PhysioNet Credentialed Health Data License. Do not redistribute the raw data.