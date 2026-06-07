# Favorita Demand Forecasting & Replenishment Planner Queue

Retail demand forecasting case that turns baseline forecast error, bias, ABC/XYZ segmentation, and replenishment assumptions into a planner exception queue.

## Business question

See `references/original-case-study.md` for detailed case framing, caveats, and reviewer guide.

## Data source

Corporación Favorita Grocery Sales Forecasting dataset (raw CSVs local-only). Raw data is not committed. Place downloaded files under `data/raw/`.

## Repository structure

```text
README.md
LICENSE
.gitignore
requirements.txt
data/
  raw/          # local-only source files
  interim/      # local-only transformed working files
  processed/    # local-only generated datasets
notebooks/      # ordered analysis scripts/notebooks
src/            # reusable Python modules if analysis grows
dashboard/      # dashboard export/build code
docs/           # GitHub Pages static dashboard
reports/        # human-readable findings and figures
references/     # source notes, data dictionaries, original case notes
tests/          # validation tests when available
sql/            # SQL analysis when available
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run / verify

1. `pytest tests/ -q`
2. `python notebooks/01_run_pipeline.py`
3. `python dashboard/export_pages_data.py`
4. `python dashboard/export_pages_data.py --check`
5. `python -m http.server -d docs 8000`

## Public outputs

- Static dashboard: `docs/index.html`
- Findings and evidence notes: `reports/`
- Original case documentation: `references/original-case-study.md`

## Data and security policy

- Raw datasets, generated local data, credentials, environment files, database files, and archives are ignored by `.gitignore`.
- Repo keeps code, SQL, aggregate dashboard JSON, documentation, and reproducible analysis notes.
- Claims stay bounded by public dataset fields and documented assumptions.
