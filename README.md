# Predicting Drug Cardiotoxicity Concern

This project compares **frozen CLAMP embeddings, Morgan fingerprints, and Mordred descriptors** for predicting DICTrank cardiotoxicity concern. Each representation is evaluated with a neural network and a random forest on shared scaffold-separated splits.

Follow-up analyses examine training-only downsampling, decision-threshold selection, and uncertainty in model comparisons. The results highlight tradeoffs between sensitivity and specificity; no model established superiority after correction for multiple comparisons.

## Notebook

[`cardiotoxicity_analysis.ipynb`](cardiotoxicity_analysis.ipynb) contains the full workflow, results, and discussion. Saved outputs let you review the analysis without rerunning it.

## How to run

1. Open the notebook in **Google Colab**.
2. Run the cells in order, including the dependency installation cells.
3. When prompted, upload the processed dataset, `DICTrank_processed.csv`.

The CSV must contain `Standardized_SMILES` and `DICT _ Concern` columns, with concern labels `no`, `less`, and `most`. The notebook combines `less` and `most` into the positive class and excludes other labels. It starts from this processed CSV, rather than preparing it from the original dataset.

A fresh runtime requires running the earlier cells to recreate models and variables; saved outputs alone do not restore them. Detailed methods, evaluation metrics, and limitations are documented in the notebook.
