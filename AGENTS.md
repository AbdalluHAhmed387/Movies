# Agent guidance

## Project
IMDb/movie dataset exploration in a Python Jupyter notebook.

## Workflow
- Treat the notebook as the current implementation and inspect only relevant cells.
- Preserve source data and outputs; do not silently change analytical assumptions.
- Prefer vectorized pandas/NumPy operations and reproducible visualizations.
- Record data source, filtering rules, missing-value handling, and metric definitions.

## Validation
- Parse notebook JSON and validate cell structure without executing it by default.
- Add focused tests for extracted pure functions; do not create an unnecessary application framework.
- Report only checks actually run.

## Security
- Do not commit credentials or private datasets. Treat notebook outputs as reviewable public content.
