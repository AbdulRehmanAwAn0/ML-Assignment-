# Task C1 Dataset: OPUS-100 (English–Urdu)

- **Source:** Hugging Face (`Helsinki-NLP/opus-100`, config `en-ur`)
- **URL:** https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Model:** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **Size & Shape:** ~750k raw training pairs; 2,000 validation pairs; 2,000 test pairs (using a cleaned 50k training subset).

## How to Load

The notebook `C1_notebook.ipynb` automatically downloads and caches the dataset using Hugging Face `datasets`:
```python
from datasets import load_dataset
en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
