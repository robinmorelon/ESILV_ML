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

**What we kept / changed:** _to fill — check every number against the notebook outputs after "Restart & Run All"._
