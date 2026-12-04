# Task B3 Dataset: Women's E-Commerce Clothing Reviews

- **Source:** Kaggle (`nicapotato/womens-ecommerce-clothing-reviews`)
- **URL:** https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
- **Size & Shape:** 23,486 reviews × 10 columns; target: `Rating` 1–5 (heavily skewed towards 5)

## How to Download

1. **Via Kaggle CLI** (requires `~/.kaggle/kaggle.json`):
   ```bash
   kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p data/
   ```
2. **Or via the notebook's automatic fallback:** `B3_notebook.ipynb` checks `data/Womens Clothing E-Commerce Reviews.csv` locally first, and if not present, downloads it from the public GitHub mirror.
