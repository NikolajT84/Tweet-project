# Tweet Project

Data science project for Computational Tools for Data Science.

## Structure

```
data/
  raw/         original, immutable data (not tracked by git)
  processed/   cleaned / intermediate data (not tracked by git)
notebooks/     Jupyter notebooks for exploration
src/           reusable Python code
results/       figures and outputs
```

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate      # Windows
# source .venv/bin/activate # macOS/Linux
pip install -r requirements.txt
```

## Data

Place the raw dataset in `data/raw/`. Data files are git-ignored, so describe here where to download them.
