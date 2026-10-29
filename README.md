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

The project uses the [US Election 2020 Tweets](https://www.kaggle.com/datasets/manchunhui/us-election-2020-tweets) dataset from Kaggle.

To download it, run the first cell of [`notebooks/explore_data.ipynb`](notebooks/explore_data.ipynb). It uses `kagglehub` to save the CSV files into `data/raw/`. The data files are git-ignored, so everyone downloads their own copy.
