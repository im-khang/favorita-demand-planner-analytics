# Data Policy

## Source

Corporación Favorita Grocery Sales Forecasting public dataset. Raw CSVs are local-only and ignored by git.

## Folder policy

- `raw/`: local-only raw files or explicitly public sample files.
- `interim/`: local-only working outputs.
- `processed/`: local-only generated datasets.

## Git policy

Raw/private data and generated outputs are ignored by `.gitignore`. Only `.gitkeep` placeholders or explicitly sample-safe files are tracked.

## Claim boundary

Planner queue rows are review candidates, not automatic purchase actions. Public data lacks true stock-on-hand, supplier lead time history, and purchase orders.
