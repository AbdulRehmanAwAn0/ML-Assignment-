# AI-101 Machine Learning Assignment — Three Data Modalities

| Field | Details |
| :--- | :--- |
| **Student Name** | Abdul Rehman |
| **Roll Number** | 70150542 |
| **Section** | A |
| **Course** | Introduction to Artificial Intelligence (AI-101) — Fall 2026 |
| **Instructor** | Dr. Muhammad Awais (Department of Intelligent Systems, The University of Lahore) |
| **Graded Tasks (3)** | `A1`, `B1`, `C1` |
| **Bonus Tasks (6)** | `A2`, `A3`, `B2`, `B3`, `C2`, `C3` |

---

## Repository Structure & Deliverables

### Pool A — Numerical Data
| Task ID | Task | Role | Notebook | Report |
| :--- | :--- | :--- | :--- | :--- |
| **A1** | Breast Cancer Diagnosis | Graded | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70150542_A1_Report.pdf](A1_Breast_Cancer/report/70150542_A1_Report.pdf) |
| **A2** | Concrete Compressive Strength | Bonus | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70150542_A2_Report.pdf](A2_Concrete_Strength/report/70150542_A2_Report.pdf) |
| **A3** | Dry Bean Variety Recognition | Bonus | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70150542_A3_Report.pdf](A3_Dry_Bean/report/70150542_A3_Report.pdf) |

### Pool B — Mixed (Numerical + Text) Data
| Task ID | Task | Role | Notebook | Report |
| :--- | :--- | :--- | :--- | :--- |
| **B1** | Fraudulent Job Postings | Graded | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70150542_B1_Report.pdf](B1_Fake_Job_Postings/report/70150542_B1_Report.pdf) |
| **B2** | Wine Critic-Score Prediction | Bonus | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70150542_B2_Report.pdf](B2_Wine_Reviews/report/70150542_B2_Report.pdf) |
| **B3** | Clothing Review Star Rating | Bonus | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70150542_B3_Report.pdf](B3_Clothing_Reviews/report/70150542_B3_Report.pdf) |

### Pool C — Unstructured Sequence-to-Sequence Data
| Task ID | Task | Role | Notebook | Report |
| :--- | :--- | :--- | :--- | :--- |
| **C1** | English → Urdu Translation | Graded | [C1_notebook.ipynb](C1_English_Urdu_NMT/C1_notebook.ipynb) | [70150542_C1_Report.pdf](C1_English_Urdu_NMT/report/70150542_C1_Report.pdf) |
| **C2** | Abstractive News Summarisation | Bonus | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70150542_C2_Report.pdf](C2_News_Summarisation/report/70150542_C2_Report.pdf) |
| **C3** | Image Captioning | Bonus | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70150542_C3_Report.pdf](C3_Image_Captioning/report/70150542_C3_Report.pdf) |

---

## How to Run

1. **Create a Python 3.11 environment and install dependencies:**
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # Linux/macOS:
   source venv/bin/activate

   pip install -r requirements.txt
   ```
2. **Download datasets:** Follow the instructions in each task's `data/README.md` (Pool A datasets load automatically via `scikit-learn` / `ucimlrepo`).
3. **Run notebooks:** Open any task folder and execute its notebook from top to bottom (`jupyter notebook`). All random seeds are fixed (`SEED = 42`) for reproducibility.
