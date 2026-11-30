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
