# Tweet Project

Data science project for Computational Tools for Data Science: finding coordinated content in 2020 US election tweets.

## Structure

```
data/
  raw/         original, immutable data (not tracked by git)
  processed/   cleaned / intermediate data (not tracked by git)
notebooks/     Jupyter notebooks (main_notebook.ipynb contains all project code)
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

To download it, run the first cells of [`notebooks/main_notebook.ipynb`](notebooks/main_notebook.ipynb). It uses `kagglehub` to save the CSV files into `data/raw/`. The data files are git-ignored, so everyone downloads their own copy.

## Running the code
Open [`notebooks/main_notebook.ipynb`](notebooks/main_notebook.ipynb) and run it from top to bottom. Intermediate files are written to `data/processed/` and figures and tables to `results/`.

A full run takes a while: computing MinHash signatures for about 1.2 million tweets (Section 3) and the permutation tests (Section 9) are the slowest steps.
