# Wildfire ML Project — ESILV ML 2026

Machine Learning project on US wildfires (weather, vegetation and remoteness attributes).
Dataset: [US Wildfire Data (plus other attributes) — Kaggle](https://www.kaggle.com/datasets/capcloudcoder/us-wildfire-data-plus-other-attributes)

## Structure

```
├── requirements.txt     # pinned dependencies
├── data/                # dataset + column description
├── notebooks/           # 01 EDA → 02 preprocessing → 03 baseline → 04 advanced/eval
├── report/              # Report_Wang_Dubreuil_Morelon_Schiratti.pdf (+ HTML source, figures)
├── ai_governance/       # CONTRIBUTIONS.md, PROMPT_LOG.md, AI_AUDIT.md
└── docs/                # course material (not submitted)
```

## Setup

```bash
uv sync
uv run jupyter lab
```

Without uv: `pip install -r requirements.txt`.

After `uv add <pkg>`, regenerate the pinned file:

```bash
uv export --format requirements-txt --no-hashes --no-emit-project -o requirements.txt
```
