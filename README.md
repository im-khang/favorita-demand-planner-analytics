# Favorita Demand Forecasting & Replenishment Planner Queue

Which store/item/family combinations deserve planner review first based on baseline forecast accuracy, bias, demand importance, variability, and replenishment assumptions?

## Business question

Which store/item/family combinations deserve planner review first based on baseline forecast accuracy, bias, demand importance, variability, and replenishment assumptions?

## Reviewer guide

1. `notebooks/01_run_pipeline.py` — controlled Favorita pipeline.
2. `dashboard/lib/metrics.py` — tested metric formulas.
3. `tests/` — metric and exporter tests.
4. `docs/index.html` and `docs/assets/data/*.json` — static dashboard payload.
5. `references/original-case-study.md` — detailed framing and caveats.

## Data source

Corporación Favorita Grocery Sales Forecasting public dataset. Raw CSVs are local-only and ignored by git.

## Repository structure

```text
README.md
LICENSE
.gitignore
requirements.txt
data/
  raw/          # source/sample input files or local-only raw data
  interim/      # local-only transformed working files
  processed/    # local-only generated datasets
notebooks/      # ordered analysis notebooks/scripts
src/            # reusable project code
dashboard/      # BI/dashboard files or dashboard export code
docs/           # documentation and evaluation notes
reports/        # human-readable findings and figures
references/     # source notes, papers, dictionaries, original materials
scripts/        # verification or utility scripts
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run / verify

```bash
python3 scripts/verify.py
```

## Public outputs

- Dashboard or public artifact: `Static dashboard JSON, tested metrics, pipeline script, and planner queue framing.`
- Findings and evidence notes: `reports/`
- Evaluation notes: `docs/`
- Supporting references: `references/`

## Claim boundary

Planner queue rows are review candidates, not automatic purchase actions. Public data lacks true stock-on-hand, supplier lead time history, and purchase orders.

## Data and security policy

- Credentials, environment files, local raw data, generated working data, databases, archives, and scratch outputs are ignored by `.gitignore`.
- Public repo keeps only shareable code, sample-safe artifacts, documentation, dashboard files, and evidence summaries.
- Claims stay bounded by available data and documented assumptions.
