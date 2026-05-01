# CENG463 Machine Learning Take-Home Midterm

This repository contains the reproducible notebooks, generated outputs, and report drafts for the CENG463 Machine Learning take-home midterm.

## Structure

- `notebooks/`: Jupyter notebooks for Questions 1–5
- `reports/`: Report for each question
- `outputs/figures/`: generated figures
- `outputs/tables/`: generated tables
- `data/`: local dataset folder

## Environment

Create and activate a virtual environment, then install the dependencies:

```bash
pip install -r requirements.txt
```

## External Dataset

Question 2 uses the Credit Card Fraud Detection dataset from Kaggle:
mlg-ulb/creditcardfraud

Download creditcard.csv from:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud?resource=download

and place it at:
data/creditcard.csv

## Reproducibility

All notebooks use fixed random seeds where applicable. Generated figures and tables are saved under the outputs/ directory.
