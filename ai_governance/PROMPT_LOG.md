# Prompt Log

Document 4–6 high-stakes interactions (at least 1 per student): feature engineering & leakage prevention, statistical test / assumption checking, model selection, hyperparameter tuning, metric choice.
Show the iteration from a bare prompt to a constrained one.

---

## Entry 1 — _Title_

- **Author:** _name_
- **Date:** _YYYY-MM-DD_
- **Tool / model:** _e.g. Claude, ChatGPT_
- **Module:** _M1–M4_
- **Decision at stake:** _what this prompt was used to decide_

**Bare prompt (v1):**
```
...
```

**Problem with v1 output:** _what was wrong or missing_

**Constrained prompt (v2):**
```
Data schema: ...
Leakage boundaries: ...
Assumptions to verify: ...
Fallback if assumption fails: ...
```

**What we kept / changed:** _human decision and justification_

---

## Entry 0 — Project scaffolding (setup)

- **Author:** Robin MORELON
- **Date:** 2026-11-30
- **Tool / model:** Claude Code (Claude Opus 5.5)
- **Module:** shared
- **Decision at stake:** repository structure and environment setup

**Prompt:**
```
Met en place l'architecture dans le dossier. Setup l'environnement avec uv.
```

**AI output:** folder tree matching the mandatory Moodle zip structure, uv environment (Python 3.13, pinned `requirements.txt`), governance templates, 4 starter notebooks (data loading + fixed seed).

**What we kept / changed:** Kept the uv environment (Python 3.13, pinned `requirements.txt`) and the governance templates. Simplified the proposed architecture, which was over-engineered for a 4-week project: removed the `src/` package (empty module stubs), the `models/` and `report/figures/` folders, and the nested `data/raw/` / `data/processed/` split. The final layout keeps only the mandatory Moodle zip structure (`notebooks/`, `report/`, `ai_governance/`, `requirements.txt`) plus a flat `data/` folder, with one notebook per module. Each notebook now loads the data through a simple relative path and fixes the random seed itself.

---

## Entry 0b — EDA conclusions written in English (M1)

- **Author:** Robin MORELON
- **Date:** 2026-11-30
- **Tool / model:** Claude Code (Claude Opus 5.5)
- **Module:** M1 — Data & EDA (`notebooks/01_eda.ipynb`)
- **Decision at stake:** wording of the final "Conclusions for preprocessing" markdown cell (handover to M2)

**Prompt:**
```
Donne moi le markdown pour la dernière cellule basé sur mes résultats. Utilise un anglais simple et synthétique.
```

**AI output:** a structured English summary of the EDA results (target imbalance, missing weather coded as -1, leakage columns to drop, data quality issues, main signals, redundancy, encoding and split recommendations).

**What we kept / changed:** kept the structure and the wording of the AI summary. After "Restart & Run All" we checked every number of the conclusion against the cell outputs; the numbers that no cell computed (missing weather by class, Spearman ρ, % of large fires by cause and by month, medians by class, exact zeros) are now printed by a new cell "Numbers used in the conclusion". 25 numbers checked: 24 match and 1 was wrong, the Spearman ρ of `putout_time` (0.47 instead of 0.58), now corrected (see AI_AUDIT, Flaw 5).

---

## Entry 1 — Baseline implementation under leakage constraints (M3)

- **Author:** Matéo Dubreuil
- **Date:** 2026-12-01
- **Tool / model:** Claude Code (Claude Opus 5.5)
- **Module:** M3 — Baseline & Standard Models (`notebooks/03_baseline_models.ipynb`)
- **Decision at stake:** which data, features and metrics to use for the baseline, without leakage

**Bare prompt (v1):**
```
Tu peux faire directement la version propre sur le notebook. Une version juste propre mais qui reste très simple.
```

**Problem with v1 output:** on its own, this prompt does not say which data to use, which columns are forbidden or which metrics matter.
The notebook template still read the raw CSV, and M2 still had `stat_cause_descr` in `cat_features`.
Following the existing code, a model would have re-split the raw data (different rows from the rest of the team)
and kept the cause, which is leakage.

**Constrained prompt (v2):** constraints written first in a work plan, then given with each step:
```
Data schema: use data/processed/{train,val,test}.csv from M2 (stratified 60/20/20, seed 42).
  Target large_fire (0/1, 14.5 % positives). Vegetation is a code -> read as string.
Leakage boundaries: drop stat_cause_descr (known only after the investigation).
  Preprocessing inside a Pipeline, fitted on train only. Test set not used.
Assumptions to verify: same positive rate in each split, all 18 features used, no ConvergenceWarning.
  Metrics: precision / recall / F1 of the large class, macro F1, balanced accuracy, ROC-AUC, PR-AUC
  (random reference = 0.145). Stratified 5-fold CV on train + one evaluation on val.
Fallback if assumption fails: raise max_iter if the model does not converge;
  handle_unknown="ignore" if a category appears in val but not in train.
```

**What we kept / changed:** kept the structure (Dummy + logistic regression with class_weight="balanced").
Checked every output after "Restart & Run All": 33,220 / 11,073 / 11,074 rows, 14.5 % large fires in each split,
97 features after preprocessing (M2 had 110 = 97 + the 13 cause categories, so the cause is gone).
Changed the interpretation of the coefficients and re-checked the numbers in the conclusion (see AI_AUDIT, Flaws 1 and 2).

---

## Entry 2 — Advanced models and final evaluation without test leakage (M4)

- **Author:** Thomas Schiratti
- **Date:** 2026-12-09
- **Tool / model:** GitHub Copilot (VS Code)
- **Module:** M4 — Advanced Models & Evaluation (`notebooks/04_advanced_evaluation.ipynb`)
- **Decision at stake:** which models to try, how to tune them, how to choose the threshold and how to evaluate on the test set without leakage

**Bare prompt (v1):**
```
dit moi étape par étape ce que je dois faire
```

**Problem with v1 output:** the prompt does not say which data, preprocessing or metrics to use, so the first answer
was generic and was not tied to the team's code. The first version of the notebook had its own `load_split`, its own
metric function without macro F1, and a `%pip install` cell. It did not follow the M3 conventions.
Its threshold was compared on validation at 0.5 and on test at another value (see AI_AUDIT, Flaw 3).

**Constrained prompt (v2):**
```
Data schema: use data/processed/{train,val,test}.csv (stratified 60/20/20, seed 42), target large_fire (14.5 % positives),
  same preprocessor as M3 (Matéo's notebook), Vegetation read as string.
Leakage boundaries: drop stat_cause_descr. Preprocessing inside a Pipeline, fitted on train only.
  Tuning (RandomizedSearchCV, stratified 5-fold, PR-AUC) on train only. Threshold chosen on validation.
  Test set used once at the end; model and threshold not changed afterwards.
Assumptions to verify: same split sizes and positive rate as M3, 97 features after preprocessing,
  validation and test compared at the same threshold.
Fallback if assumption fails: re-run the notebook from top to bottom and copy the numbers from the outputs.
```
The v2 prompt was written as "base yourself on the code made by Matéo and adjust what I did for week 3".

**What we kept / changed:** kept the three tree ensembles (random forest, XGBoost, LightGBM), the PR-AUC-based tuning and the bootstrap
confidence intervals on the test set. Aligned the notebook with M3 (same `load_split`, same checks, same metrics including macro F1),
removed the install cell, and added the validation metrics at the chosen threshold. Re-ran the whole notebook and replaced
every number of the conclusion (see AI_AUDIT, Flaws 3 and 4). The SHAP reading in the conclusion is still to be completed by hand.

**Later update:** the published notebook was subsequently re-run, its conclusion updated, and a SHAP interpretation added.
