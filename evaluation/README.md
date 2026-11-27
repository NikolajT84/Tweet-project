# Account-community evaluation

Author: Orestis Chairani

This notebook extends the team's account-graph analysis using
Junjie's saved temporal-analysis tables.

## What it evaluates

- Louvain compared with connected components.
- Five random seeds at resolutions 0.5, 1.0 and 2.0.
- Agreement with the seed-42, resolution-1.0 reference.
- Significant one-minute pairs crossing community boundaries.

## Inputs

The two required tables are included in `inputs/`:

- `account_edges_60min_untested.csv`: observed account connections;
  edge weights count distinct content groups co-posted within 60 minutes.
- `account_edges_1min.csv`: saved one-minute statistical test results.

## Running the notebook

Tested with Python 3.13.5.

Install the packages if needed:

```bash
python -m pip install -r requirements.txt
```

Open this `evaluation` folder in VS Code, open
`account_group_evaluation.ipynb`, select the Python environment,
and run all cells in order.

Outputs are saved in `results/`: two CSV tables, PNG and PDF figures,
and metadata recording the experiment settings and package versions.

## Interpretation

ARI measures agreement between groupings, not detection accuracy.
All modularity scores use resolution 1.0.

The temporal flags remain fixed; this notebook does not repeat the
permutation test. Community stability and internal flagged pairs
do not independently establish coordination or bot activity.