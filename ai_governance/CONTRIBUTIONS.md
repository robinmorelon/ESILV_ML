# Contributions — Ownership Matrix

Each student owns exactly one module and must be able to explain every line of it during the oral defense.

| Module | Owner | Files | Description |
|---|---|---|---|
| M1 — Data & EDA | Robin Morelon | `notebooks/01_eda.ipynb` | Loading, data quality, missing values, exploratory analysis |
| M2 — Preprocessing & Features | Christophe Wang | `notebooks/02_preprocessing.ipynb` | Train/val/test split, leakage-safe pipeline, encoding, feature selection |
| M3 — Baseline & Standard Models | Matéo Dubreuil | `notebooks/03_baseline_models.ipynb` | Baselines (majority class, logistic regression with balanced class weights), metrics for the imbalanced target, 5-fold stratified CV on train, validation results, reading of the coefficients |
| M4 — Advanced Models & Evaluation | Thomas Schiratti | `notebooks/04_advanced_evaluation.ipynb` | Ensembles (random forest, XGBoost, LightGBM), tuning, threshold choice, final test evaluation with bootstrap confidence intervals, SHAP |

## Shared work

| Week | Task | Contributors |
|---|---|---|
| Week 1 | Project specification (topic, dataset, problem statement, baseline and evaluation strategy) | Christophe Wang (first version, all the content), Matéo Dubreuil (rewriting and final version) |
| Week 2 | Repository setup (folder structure, uv environment, pinned requirements, dataset, governance templates) | Robin Morelon |
| Week 2 | M1: exploratory data analysis and conclusions for preprocessing | Robin Morelon |
| Week 2 | M2: target, columns removed for leakage, missing values, stratified 60/20/20 split, preprocessing pipeline, saved splits | Christophe Wang |
| Week 2 | M3: baselines (majority class, logistic regression), cross-validation, validation results | Matéo Dubreuil |
| Week 2 | Leakage fix in notebooks 01–02 (cause removed from the features, notebook 01 re-run) | Matéo Dubreuil |
| Week 2 | Week 2 submission (zip checked by re-running notebooks 01–03) | Matéo Dubreuil |
| Week 3 | M4: advanced models (random forest, XGBoost, LightGBM) compared with the baseline, threshold, final test evaluation, SHAP | Thomas Schiratti |
| Week 3 | Week 3 cross-check of notebook 04 (re-run in the project environment, feature selection experiment 5.1 and error analysis 5.2 added, every number of the conclusion checked against the outputs; done with Claude Code) | Matéo Dubreuil |
| Week 3 | Week 3 submission (zip checked by re-running notebooks 01–04) | Matéo Dubreuil |
| Week 4 | M1: every number of the EDA conclusion computed in the notebook, `putout_time` parsing fixed (ρ 0.47 → 0.58) | Robin Morelon |
| Week 4 | M2: feature selection (mutual information, RFE, L1) and check of zeros and extreme values, on the training set only | Christophe Wang |
| Week 4 | M3: notebook header and module description aligned with the real baselines | Matéo Dubreuil |
| Week 4 | M4: recall-oriented threshold (F2), macro F1, test evaluation at both thresholds | Thomas Schiratti |
| Week 4 | Final integration (merge of the four final branches, notebooks 01 and 04 re-run, M4 conclusion and governance corrections completed; done with Claude Code) | Matéo Dubreuil |
| Week 4 | Final report (first draft with Claude Code, PROMPT_LOG Entry 4; numbers checked against the notebooks) | Christophe Wang, Matéo Dubreuil, Robin Morelon, Thomas Schiratti |
| Week 4 | Presentation (first draft with Claude Code, PROMPT_LOG Entry 4) | Christophe Wang, Matéo Dubreuil, Robin Morelon, Thomas Schiratti |

## Governance entries per student

| Student | PROMPT_LOG entries | AI_AUDIT entries |
|---|---|---|
| Matéo Dubreuil | Entry 1, Entry 4 | Flaw 1, Flaw 2 |
| Thomas Schiratti | Entry 2 | Flaw 3, Flaw 4 |
| Robin Morelon | Entry 0, Entry 0b | Flaw 5 |
| Christophe Wang | Entry 3 | Flaw 6 |
