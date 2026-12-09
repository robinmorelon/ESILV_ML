# AI Audit — "Catch & Correct" Report

Document at least 4 substantive flaws caught in AI outputs (at least 1 per student), with root-cause analysis and a verified fix.
Examples: preprocessing fitted before the split, wrong metric on imbalanced data, violated test assumptions, hallucinated APIs or references.

---

## Flaw 1 — _Title_

- **Caught by:** _name_
- **Date:** _YYYY-MM-DD_
- **Module / file:** _e.g. M2, `src/preprocessing.py`_
- **Category:** _data leakage / metric / statistical assumption / hallucinated API / other_

**AI output (flawed):**
```python
...
```

**Why it is wrong (root cause):** _explanation_

**How we detected it:** _test, check, plot, documentation…_

**Fix:**
```python
...
```

**Verification:** _metric before vs after, test that now passes, etc._

---

## Flaw 1 — Wrong reading of the logistic regression coefficients

- **Caught by:** Matéo Dubreuil
- **Date:** 2026-12-01
- **Module / file:** M3, `notebooks/03_baseline_models.ipynb` (section 4.3)
- **Category:** statistical assumption

**AI output (flawed):**
```markdown
Features are standardised, so coefficients can be compared.
```
(above a cell printing the 10 largest coefficients over all 97 features)

**Why it is wrong (root cause):** only the 15 numeric features go through `StandardScaler`.
The one-hot columns (state, month, vegetation) stay 0/1, so their coefficients are on another scale
and cannot be compared with the numeric ones. State dummies also overlap with latitude and longitude,
and states with few fires get extreme coefficients: Hawaii −4.13 with 68 fires in train, Maryland +2.13 with 46.

**How we detected it:** the "top 10" was almost only state dummies. We checked the ColumnTransformer
(the scaler is only in the numeric branch) and counted the fires per state in train.

**Fix:**
```markdown
Numeric features are standardised, so their coefficients can be compared with each other.
One-hot columns (state, month, vegetation) are 0/1, so they are on a different scale:
compare them within their own group.
```
The month coefficients are now printed as a separate group, and the conclusion says that state coefficients
are unreliable for small states.

**Verification:** the month coefficients, read within their group, match the EDA
(June to September positive, December to February negative).

---

## Flaw 2 — Numbers in the conclusion not taken from the notebook

- **Caught by:** Matéo Dubreuil
- **Date:** 2026-12-01
- **Module / file:** M3, `notebooks/03_baseline_models.ipynb` (conclusion)
- **Category:** other (reproducibility)

**AI output (flawed):**
```markdown
The model finds 1,265 of the 1,607 large fires (79 %), but it also raises 2,193 false alarms.
```

**Why it is wrong (root cause):** the confusion matrix was computed in a separate script
where the numeric columns were listed in a different order. The solver then converges to a slightly
different solution, so the counts differ from the notebook's model.

**How we detected it:** re-ran the notebook code and printed `confusion_matrix(y_val, logreg.predict(X_val))`:
`[[7268, 2198], [343, 1264]]`.

**Fix:** numbers taken from the notebook output: 1,264 large fires found, 2,198 false alarms.

**Verification:** 1,264 + 343 = 1,607 large fires in val. The metrics in the table (recall 0.787, F1 0.499) are unchanged.

---

## Flaw 3 — Validation and test metrics compared at different thresholds

- **Caught by:** Thomas Schiratti
- **Date:** 2026-12-09
- **Module / file:** M4, `notebooks/04_advanced_evaluation.ipynb` (sections 4–6 and conclusion)
- **Category:** metric

**AI output (flawed):**
```markdown
The gap between validation precision (0.69) and test precision (0.97) is large ... it should be checked
(e.g. near-duplicate fires across splits) before being quoted in the report.
```
The validation table (precision 0.686) was computed at the default threshold 0.5, while the test table
(precision 0.974) used the threshold 0.784 chosen on validation.

**Why it is wrong (root cause):** precision and recall depend on the decision threshold. The two numbers were
not comparable, so the "gap" was an artefact of the comparison, not a sign of leakage between splits.

**How we detected it:** we noticed that the two tables did not use the same threshold, and printed the
validation metrics at the chosen threshold.

**Fix:**
```python
val_proba = final.predict_proba(X_val)[:, 1]
pd.DataFrame({"threshold 0.5": compute_metrics(y_val, (val_proba >= 0.5).astype(int), val_proba),
              f"threshold {THRESHOLD:.3f}": compute_metrics(y_val, (val_proba >= THRESHOLD).astype(int), val_proba)}).T.round(3)
```
The conclusion now compares validation and test at the same threshold and no longer talks about duplicates.

**Verification:** at the chosen threshold (0.745) the validation precision is 0.948, recall 0.673, F1 0.787;
the test gives 0.965, 0.670 and 0.791. The two sets agree.

**Later update:** these numbers describe the earlier run. The subsequently published notebook uses threshold
0.788 and compares validation and test at that same threshold.

---

## Flaw 4 — Conclusion numbers not reproducible after a re-run

- **Caught by:** Thomas Schiratti
- **Date:** 2026-12-09
- **Module / file:** M4, `notebooks/04_advanced_evaluation.ipynb` (conclusion)
- **Category:** other (reproducibility)

**AI output (flawed):**
```markdown
Final result on the test set (XGBoost, threshold 0.784 ...): recall 0.662, precision 0.974, F1 0.788, PR-AUC 0.845.
```

**Why it is wrong (root cause):** the conclusion was written from the outputs of an earlier run, made with another
version of XGBoost. After the notebook was re-run with the pinned environment, the random search selected other
hyperparameters (`max_depth` 7 instead of 6), so the threshold and every metric changed.

**How we detected it:** we re-ran the notebook from top to bottom after merging the week 2 changes and
compared the new outputs with the text of the conclusion.

**Fix:** all numbers of the conclusion were replaced by the outputs of the re-run (threshold 0.745, recall 0.670,
precision 0.965, F1 0.791, PR-AUC 0.847), and the `%pip install` cell was replaced by an import check,
since the versions are pinned in `requirements.txt`.

**Verification:** the tables of the conclusion now match the cell outputs line by line.

**Later update:** the notebook was subsequently re-run and its conclusion updated; the published results use
threshold 0.788, recall 0.662, precision 0.980, F1 0.791 and PR-AUC 0.846 on the test set.

---

## Flaw 5 — Wrong Spearman ρ for `putout_time` in the EDA conclusion

- **Caught by:** Robin Morelon
- **Date:** 2026-12-09
- **Module / file:** M1, `notebooks/01_eda.ipynb` (conclusion)
- **Category:** other (reproducibility)

**AI output (flawed):**
```markdown
- `fire_size`, `fire_mag`: derived from the target (Spearman ρ = 0.84 for `fire_mag`).
- `putout_time` (ρ = 0.47) and containment dates: only known after the fire.
- Missing weather is not random: 26.9 % for class B vs 19.0 % for class G → add a missing indicator.
- Cause: lightning fires are often large (49 % large fires), debris burning and children fires rarely (< 4 %).
```
To check these numbers, the first version of the new cell computed the duration with:
```python
putout_hours = pd.to_timedelta(df["putout_time"], errors="coerce").dt.total_seconds() / 3600
```

**Why it is wrong (root cause):** no cell of the notebook computed these numbers, so nobody could check them.
When we computed them, the ρ of `putout_time` was wrong: the column mixes two formats, "21 days 00:00:00" (22,949 fires)
and a bare "21" (4,528 fires, values from 0 to 371, so days). `pd.to_timedelta` reads a bare "21" as 21 nanoseconds,
so these 4,528 fires get a duration close to 0. This parsing gives exactly 0.47, the value quoted in the conclusion.

**How we detected it:** the "check every number" step of PROMPT_LOG Entry 0b. We compared the parsed durations with the raw
strings and saw that the values without "days" became nanoseconds.

**Fix:**
```python
# putout_time mixes "21 days 00:00:00" and "21": both mean days (pd.to_timedelta would read "21" as 21 nanoseconds)
putout_days = df["putout_time"].str.split().str[0].astype(float)
print("Spearman with fire_size: fire_mag", round(df["fire_mag"].corr(df["fire_size"], method="spearman"), 2),
      "| putout_time", round(putout_days.corr(df["fire_size"], method="spearman"), 2))
```
The conclusion now says ρ = 0.58. Every other number of the conclusion is printed by the new cell
"Numbers used in the conclusion" or by an earlier cell.

**Verification:** 25 numbers of the conclusion checked, 24 match and 1 corrected (ρ of `putout_time`: 0.47 → 0.58).
The decision does not change: `putout_time` is still dropped (leakage).

---

## Flaw 6 — Feature selection decided on the validation set with one ROC-AUC number

- **Caught by:** Christophe Wang
- **Date:** 2026-12-09
- **Module / file:** M2, `notebooks/02_preprocessing.ipynb` (sections 7 and 8)
- **Category:** metric / data leakage

**AI output (flawed):** answer to the bare prompt of PROMPT_LOG Entry 3 (not applied):
```python
def val_auc(pipe):
    pipe.fit(X_train, y_train)
    return roc_auc_score(y_val, pipe.predict_proba(X_val)[:, 1])
...
l1_selector = SelectFromModel(
    LogisticRegression(penalty="l1", solver="liblinear", C=0.05,
                       class_weight="balanced", random_state=RANDOM_STATE))
```
```markdown
**Conclusion.** ... The validation ROC-AUC stays almost the same, so we keep the reduced feature set for the linear models.
```

**Why it is wrong (root cause):** the choice of features is made on the validation set, which M4 needs untouched
to choose its threshold, and from a single split, so there is no standard deviation to tell a real difference from noise.
ROC-AUC is also not the team's metric: with 14.5 % positives we compare models with PR-AUC.
The conclusion was written before the code had been run, so it states a result instead of reading one.
Finally, `penalty="l1"` is deprecated since scikit-learn 1.8.

**How we detected it:** we re-ran the v1 protocol outside the notebook. On validation, ROC-AUC is 0.8680 with all
97 columns and 0.8676 with L1 (C = 0.05, 55 columns), so v1 would keep the reduced set. With stratified 5-fold CV
on the training set, PR-AUC is 0.6035 (std 0.0105) with all columns and 0.5995 (std 0.0123) with L1:
the reduced set brings nothing, and the difference is smaller than the std. The v1 call also raises
"FutureWarning: 'penalty' was deprecated in version 1.8 and will be removed in 1.10".

**Fix:** the comparison now uses the training set only, with the selector inside the Pipeline and the M3 model:
```python
def l1(C):
    # l1_ratio=1.0 is the L1 (Lasso) penalty; penalty="l1" is deprecated in scikit-learn 1.9
    return SelectFromModel(LogisticRegression(l1_ratio=1.0, solver="liblinear", C=C,
                                              class_weight="balanced", random_state=0))
...
pipe = Pipeline([("prep", prep), ("select", sel), ("clf", lr())])
res = cross_validate(pipe, Xtr, ytr, cv=cv, scoring="average_precision", return_estimator=True)
```
The reading is written from the outputs: mean, std and stability for each method, compared with "no selection".

**Verification:** sections 7 and 8 never use `X_val` or `X_test`. "No selection" gives 0.604 (std 0.011);
the best selector (L1, C = 0.1) gives 0.602 (std 0.010), so the decision is now to keep all 97 columns
instead of the reduced set proposed by v1. The notebook runs from top to bottom with 0 ConvergenceWarning,
and `l1_ratio=1.0` gives the same sparse coefficients as `penalty="l1"` without the deprecation warning.
