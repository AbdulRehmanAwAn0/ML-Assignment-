# Task A3 Dataset: Dry Bean Dataset

- **Source:** UCI Machine Learning Repository (ID 602)
- **URL:** https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
- **Size & Shape:** 13,611 samples × 16 numeric shape features; 7 imbalanced classes (`BARBUNYA`, `BOMBAY`, `CALI`, `DERMASON`, `HOROZ`, `SEKER`, `SIRA`)

## How to Load

The notebook `A3_notebook.ipynb` automatically loads the dataset using `ucimlrepo`:
```python
from ucimlrepo import fetch_ucirepo
dry_bean = fetch_ucirepo(id=602)
X = dry_bean.data.features
y = dry_bean.data.targets.iloc[:, 0]
```

If offline, download `Dry_Bean_Dataset.xlsx` from the UCI URL above into this `data/` directory.
