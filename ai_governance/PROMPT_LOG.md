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

- **Author:** _name_
- **Date:** 2026-11-30
- **Tool / model:** Claude Code (Claude Opus 5.5)
- **Module:** shared
- **Decision at stake:** repository structure and environment setup

**Prompt:**
```
Met en place l'architecture dans le dossier. Setup l'environnement avec uv.
```

**AI output:** folder tree matching the mandatory Moodle zip structure, uv environment (Python 3.13, pinned `requirements.txt`), governance templates, 4 starter notebooks (data loading + fixed seed).

**What we kept / changed:** _to fill_
