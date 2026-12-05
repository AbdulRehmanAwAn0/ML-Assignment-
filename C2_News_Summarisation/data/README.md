# Task C2 Dataset: XSum (Extreme Summarisation)

- **Source:** Hugging Face (`EdinburghNLP/xsum`)
- **URL:** https://huggingface.co/datasets/EdinburghNLP/xsum
- **Size & Shape:** 226,711 BBC news articles with one-sentence summaries (204k / 11k / 11k). Subsampled with `SEED = 42` to **20,000 train / 1,000 validation / 1,000 test**.

## How to Load

The notebook `C2_notebook.ipynb` automatically loads the dataset using Hugging Face `datasets`:
```python
from datasets import load_dataset
xsum = load_dataset("EdinburghNLP/xsum")
```
