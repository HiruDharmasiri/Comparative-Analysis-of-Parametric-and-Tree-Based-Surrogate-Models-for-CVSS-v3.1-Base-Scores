# CVSS Model

CVSS v3.x base-score prediction project using statistical and tree-based models.

## Prerequisites

- Python 3.11 or newer
- uv installed

Check tools:

```powershell
python --version
uv --version
```

## Installation

From the project root, install all dependencies from `pyproject.toml`:

```powershell
uv sync
```

This creates a managed virtual environment and installs:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- statsmodels
- xgboost
- shap
- ipython

## Running

### Run the notebook pipeline

Open `main.ipynb` in VS Code and run all cells.

If you prefer terminal launch:

```powershell
uv run jupyter notebook main.ipynb
```

If Jupyter is missing in your environment, install it once:

```powershell
uv add notebook
uv sync
```

## Project Data Paths

- Raw input JSON: `cvss_raw_data/nvdcve-2.0-2025.json`
- Processed outputs: `data/`
- Trained models: `models/`
- Reports and explainability outputs: `results/`

## Troubleshooting

- Dependency install fails: run `uv sync --refresh`
- Environment mismatch: remove `.venv` and run `uv sync` again
- Notebook kernel issue in VS Code: select the interpreter from the uv-created environment
