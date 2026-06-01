# ClauseMatch: Contract Clause Similarity with Siamese NLP Models

A deep learning assignment focused on contract clause similarity detection using text pair classification. The notebook compares a BiLSTM + attention model and a Siamese CNN model to classify whether two clauses belong to the same contract category.

## 📌 Project Overview

- Implements pairwise clause similarity detection from raw CSV clauses
- Builds and evaluates two models:
  - `BiLSTM + Attention`
  - `Siamese CNN`
- Produces metrics such as accuracy, precision, recall, F1-score, and AUC
- Designed for use in Google Colab with dataset loading from Google Drive

## 📁 Repository Contents

- `i222037__Abdul_Wasay_A2_CS_452.ipynb` — main Jupyter notebook with the full workflow
- `i222037_Abdul_Wasay_A2_CS_452_Report.pdf` — assignment report
- `requirements.txt` — Python package dependencies
- `.gitignore` — ignored files for Git

## 🚀 How to Use

1. Open the notebook in Google Colab or Jupyter.
2. Update the dataset path in the notebook if needed:

```python
DATA_DIR = '/content/drive/MyDrive/data'
```

3. If using Colab, mount Google Drive before running the notebook:

```python
from google.colab import drive
drive.mount('/content/drive')
```

4. Run the notebook cells to load data, build models, train, and evaluate.

## 📦 Recommended Dependencies

Install dependencies with:

```bash
pip install -r requirements.txt
```

## 🧠 Notes

- The notebook expects CSV files in a single folder, with each file representing a clause category.
- The first column in each CSV is treated as clause text.
- Pair generation creates balanced same-class and different-class examples.

## 🏷️ Suggested GitHub Repository Name

`ClauseMatch`

## 📜 License

This project is distributed under the MIT License. See `LICENSE` for details.
