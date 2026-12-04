# Task B1 Dataset: Real or Fake Job Postings (EMSCAD)

- **Source:** Kaggle (`shivamb/real-or-fake-fake-jobposting-prediction`) / Hugging Face mirror (`victor/real-or-fake-fake-jobposting-prediction`)
- **URL:** https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
- **Size & Shape:** 17,880 postings × 18 columns (17 inputs + `fraudulent` target; 866 fraudulent ≈ 4.84%)

## How to Download

1. **Via Kaggle CLI** (requires `~/.kaggle/kaggle.json`):
   ```bash
   kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/
   ```
2. **Or via the notebook's automatic fallback:** `B1_notebook.ipynb` checks `data/fake_job_postings.csv` locally first, and if not present, downloads it automatically from the Hugging Face mirror (`victor/real-or-fake-fake-jobposting-prediction`).
