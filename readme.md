## CICIDS2017 Intrusion Detection Notebooks

### Overview

- Three Google Colab–oriented notebooks walk through building an intrusion detection system on the CICIDS2017 dataset (7 days of mixed normal and attack traffic; ~2.8M flows).
- Data is loaded from Google Drive paths under `/content/drive/MyDrive/Datasets/CICIDS2017/`; adjust paths if running locally.
- Dataset homepage: [CICIDS2017 dataset](https://www.unb.ca/cic/datasets/ids-2017.html).

### Notebook Flow

1. Exploratory Data Analysis — [collab notebooks/Step 1\_ cicids2017 EDA.ipynb](collab%20notebooks/Step%201_%20cicids2017%20EDA.ipynb)
   - Loads all daily CSV splits, concatenates to one DataFrame, strips column whitespace.
   - Prints shapes, previews columns/head, and basic describe; inspects label distribution and class imbalance.
2. Data Cleaning & Preprocessing — [collab notebooks/Step 2\_ cicids2017 Data Cleaning and Preprocessing.ipynb](collab%20notebooks/Step%202_%20cicids2017%20Data%20Cleaning%20and%20Preprocessing.ipynb)
   - Reads the combined parquet from Step 1.
   - Checks/handles duplicates, missing and infinite values; visualizes missingness with `missingno`.
   - Prepares for modeling (scaling/encoding steps follow in later cells).
3. Model Implementation (ML & DL) — [collab notebooks/Step 3\_ Implementation of Models (ML & DL).ipynb](<collab%20notebooks/Step%203_%20Implementation%20of%20Models%20(ML%20&%20DL).ipynb>)
   - Loads processed data, balances benign vs attack traffic for binary classification.
   - Splits train/test, saves artifacts (test CSV, column names), and fits multiple ML/DL models (see notebook cells).

### Quick Start

- Open each notebook in Colab or Jupyter; mount Google Drive or update paths to your local dataset copies.
- Run cells in order (Step 1 → Step 2 → Step 3). Steps 2–3 expect parquet outputs from the prior step.
- Optional: replace Google Drive mounts with local file paths if running off-line.
