# Contributions — Ownership Matrix

Each student owns exactly one module and must be able to explain every line of it during the oral defense.

| Module | Owner | Files | Description |
|---|---|---|---|
| M1 — Data & EDA | Robin Morelon | `notebooks/01_eda.ipynb` | Loading, data quality, missing values, exploratory analysis |
| M2 — Preprocessing & Features | Christophe Wang | `notebooks/02_preprocessing.ipynb` | Train/val/test split, leakage-safe pipeline, encoding, feature selection |
| M3 — Baseline & Standard Models | Matéo Dubreuil | `notebooks/03_baseline_models.ipynb` | Baselines (majority class, logistic regression with balanced class weights), metrics for the imbalanced target, 5-fold stratified CV on train, validation results, reading of the coefficients |
| M4 — Advanced Models & Evaluation | Thomas Schiratti | `notebooks/04_advanced_evaluation.ipynb` | Ensembles (random forest, XGBoost, LightGBM), tuning, threshold choice, final test evaluation with bootstrap confidence intervals, SHAP |

## Shared work

| Task | Contributors |
|---|---|
| Project specification (week 1) | Matéo Dubreuil (rewriting and final version), _TBD_ |
| Leakage fix in notebooks 01–02 (cause removed from the features, notebook 01 re-run) | Matéo Dubreuil |
| Week 2 submission (zip checked by re-running notebooks 01–03) | Matéo Dubreuil |
| Week 3 experiments (advanced models compared with the baseline, final test evaluation) | Thomas Schiratti |
| Week 3 cross-check of notebook 04 (re-run in the project environment, feature selection experiment 5.1 and error analysis 5.2 added, every number of the conclusion checked against the outputs; done with Claude Code) | Matéo Dubreuil |
| Week 3 submission (zip checked by re-running notebooks 01–04) | Matéo Dubreuil |
| Final integration (merge of the four final branches, notebooks 01 and 04 re-run, M4 conclusion and governance corrections completed, done with Claude Code) | Matéo Dubreuil |
| Final report | _TBD_ |
| Presentation | _TBD_ |

## Governance entries per student

| Student | PROMPT_LOG entries | AI_AUDIT entries |
|---|---|---|
| Matéo Dubreuil | Entry 1 | Flaw 1, Flaw 2 |
| Thomas Schiratti | Entry 2 | Flaw 3, Flaw 4 |
| Robin Morelon | Entry 0, Entry 0b | Flaw 5 |
| Christophe Wang | Entry 3 | Flaw 6 |
