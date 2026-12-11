# Prompt Log

Document 4–6 high-stakes interactions (at least 1 per student): feature engineering & leakage prevention, statistical test / assumption checking, model selection, hyperparameter tuning, metric choice.
Show the iteration from a bare prompt to a constrained one.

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

**Later update:** the published notebook was subsequently re-run, its conclusion updated, and a SHAP interpretation added. Macro F1 and the feature check of M3 were added to the notebook, and a recall-oriented threshold (F2, chosen on validation) is now evaluated on the test set next to the F1 threshold.

---

## Entry 3 — Feature selection and data-quality checks without leakage (M2)

- **Author:** Christophe Wang
- **Date:** 2026-12-09
- **Tool / model:** Claude Code (Claude Opus 5.5)
- **Module:** M2 — Preprocessing & Feature Engineering (`notebooks/02_preprocessing.ipynb`)
- **Decision at stake:** whether feature selection or a fix of the zeros and extreme values improves the model, without leaking the validation or test data

**Bare prompt (v1):**
```
Add feature selection to my preprocessing notebook notebooks/02_preprocessing.ipynb.
```

**Problem with v1 output:** the answer (new session, answer-only mode, notebook of the main branch) was runnable but did not answer the right question:
- the decision is taken on `X_val` with a single ROC-AUC number and no standard deviation, while the team compares models with PR-AUC (14.5 % positives). Its conclusion ("The validation ROC-AUC stays almost the same, so we keep the reduced feature set") was written before any result (see AI_AUDIT, Flaw 6);
- only the L1 selector is inside a Pipeline; the correlation heatmap and the mutual information are computed once on the whole training set and never compared with the baseline;
- for mutual information, missing weather values are replaced by the median without a missing indicator, so the 25.7 % of fires without a weather station become ordinary median values;
- the model is not the M3 baseline (`max_iter=2000`, no `random_state`), so the results cannot be compared with M3;
- it uses `penalty="l1"`, deprecated in scikit-learn 1.8 (FutureWarning with our 1.9.1);
- it moves the save section and writes a new file `data/processed/selected_features.json`.

**Constrained prompt (v2):**
```
Data schema: X_train / y_train from cells 0-12 (33,220 rows, 14.5 % positives), 15 numeric + 3 categorical
  features, existing preprocessor (97 columns), same LogisticRegression as M3, stat_cause_descr never used.
Leakage boundaries: cells 0-14 and the saved CSVs unchanged; training set only, stratified 5-fold CV,
  selector inside the Pipeline (refitted on each fold); X_val and X_test never used; only stateless fixes.
Assumptions to verify: 97 columns after preprocessing, same model as M3, no ConvergenceWarning.
Fallback if assumption fails: stop and report (also if a cell takes more than 15 minutes); no silent change of method.
```
The full v2 also gave the code of the comparison (filter, wrapper, embedded at several sizes, CV PR-AUC, std and Jaccard stability) and of the zeros / extreme values check.

**What we kept / changed:** the three assumptions were verified (97 columns, M3 model, 0 ConvergenceWarning).
Section 7: no method beats "no selection" (CV PR-AUC 0.604, std 0.011). Mutual information gives 0.540 / 0.553 / 0.581 (k = 10 / 20 / 40),
RFE 0.499 / 0.527 / 0.532, L1 0.582 with C = 0.01 (21.6 columns) and 0.602 with C = 0.1 (65.8 columns, difference smaller than the std).
RFE with k = 20 keeps 19 state dummies, because the one-hot columns are not scaled like the numeric ones. We keep all 97 columns.
Section 8: Prec_pre_30 goes up to 13,560.8 mm (99.9 % below 1,478.4); 5.4–9.0 % of wind and 6.9–10.6 % of humidity values are exactly 0.
log1p on precipitation gives 0.604 and zeros as missing 0.602: no gain beyond the std, so the saved files are unchanged
and the zeros are listed as a limitation. All numbers were copied from the notebook outputs after a full re-run;
`git status` confirmed that `data/processed/*.csv` did not change.

---

## Entry 4 — Final report and presentation drafted from the notebooks (all modules)

- **Author:** Matéo Dubreuil
- **Date:** 2026-12-10 (references added on 2026-12-11)
- **Tool / model:** Claude Code (Claude Opus 5.5)
- **Module:** all four (`report/Report_Wang_Dubreuil_Morelon_Schiratti.pdf` and the oral slides)
- **Decision at stake:** how the final results are reported, without any claim or number that the notebooks do not support

**Bare prompt (v1):**
```
Yes, report first
```
(then, for the slides: `Yes, slides`)

**Problem with v1 output:** the prompt gives no source, no length and no rule on numbers. A model could fill the gaps
with plausible but unchecked figures (the same risk as Flaws 2 and 4) or generic text. For the slides, the first version
had too much text and looked machine-generated.

**Constrained prompt (v2):**
```
Data schema: the four executed notebooks (01-04) and their outputs are the only source of numbers;
  dataset facts not in the notebooks (1.88 million fires, 1992-2015, about 5 % large fires in 2020) come from our Week 1 spec.
Leakage boundaries: report only test results produced once by notebook 04; say that the F2 threshold
  was added after a first test evaluation.
Assumptions to verify: every number in the report matches a notebook output; each module section describes
  what its owner actually did; nothing beyond what the code shows.
Fallback if assumption fails: if a number is not in an output, leave it out or flag it; do not estimate it.
Slides: very simple, white background, only the notebooks' own figures, nothing invented, 10 minutes maximum.
```

**What we kept / changed:** all 240 numbers of the report were compared with the notebook outputs and matched.
One sentence repeated our own Flaw 1 (state coefficients compared with longitude as if they were on the same scale) and was rewritten.
On 2026-12-11 we added the References section (dataset, scikit-learn, PR curve, random forest, XGBoost, LightGBM, bootstrap, SHAP)
after reading the course's project brief. The slides were reworked three times on our feedback (less text, plain style,
cut to 12 slides for 10 minutes); the team then edited slides 3 and 4 itself, and slide 2 was redone on Matéo's
instructions with the USDA size-class table he supplied.
