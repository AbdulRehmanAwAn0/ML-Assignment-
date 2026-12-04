# Task B2 Dataset: Wine Reviews (WineEnthusiast)

- **Source:** Kaggle (`zynicide/wine-reviews`, file `winemag-data-130k-v2.csv`)
- **URL:** https://www.kaggle.com/datasets/zynicide/wine-reviews
- **Size & Shape:** 129,971 raw reviews × 13 columns; target: `points` (80–100)

## How to Download

1. **Via Kaggle CLI** (requires `~/.kaggle/kaggle.json`):
   ```bash
   kaggle datasets download -d zynicide/wine-reviews --unzip -p data/
   ```
2. **Or via the notebook's automatic fallback:** `B2_notebook.ipynb` checks `data/winemag-data-130k-v2.csv` locally first, and if not present, downloads it from the public mirror.
