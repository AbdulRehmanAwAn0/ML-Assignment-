# Task A2 Dataset: Concrete Compressive Strength

- **Source:** UCI Machine Learning Repository (ID 165)
- **URL:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Size & Shape:** 1,030 samples × 8 numeric input features; target: Concrete compressive strength (MPa)

## How to Load

The notebook `A2_notebook.ipynb` automatically loads the dataset using `ucimlrepo`:
```python
from ucimlrepo import fetch_ucirepo
concrete = fetch_ucirepo(id=165)
X = concrete.data.features
y = concrete.data.targets.iloc[:, 0]
```

If offline, download `Concrete_Data.xls` from the UCI URL above into this `data/` directory.
