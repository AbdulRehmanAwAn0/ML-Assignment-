# Task A1 Dataset: Breast Cancer Wisconsin (Diagnostic)

- **Source:** UCI Machine Learning Repository (ID 17)
- **URL:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Also available via:** `sklearn.datasets.load_breast_cancer()`

## How to Load

The notebook `A1_notebook.ipynb` automatically loads the dataset using `sklearn.datasets.load_breast_cancer()` (or `ucimlrepo.fetch_ucirepo(id=17)`), requiring no manual download.

If you prefer to download the raw files from UCI:
1. Visit https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
2. Download `wdbc.data` into this `data/` directory.
3. The dataset contains 569 samples, 30 real-valued nuclear features, and a binary diagnosis target (`M` = Malignant, `B` = Benign).
