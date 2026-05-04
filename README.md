# CENG463 Machine Learning Take-Home Midterm

This repository contains the reproducible notebooks, generated outputs, and report files for the CENG463 Machine Learning take-home midterm.

## Repository Structure

```text
CENG463_Midterm/
├── notebooks/          # Jupyter notebooks for Questions 1–5
├── reports/            # Final report and report drafts
├── outputs/
│   ├── figures/        # Generated figures
│   └── tables/         # Generated tables
├── data/               # Local dataset folder
├── README.md
└── requirements.txt
```

## Questions Covered

- **Question 1:** Regression: Regularisation, Feature Engineering, and Model Selection
- **Question 2:** Classification: Extreme Imbalance, Cost-Sensitive Learning, and Calibration
- **Question 3:** Dimensionality Reduction: Autoencoders and Manifold Learning
- **Question 4:** Clustering: Gaussian Mixture Models, Cluster Ensembles, and Stability Analysis
- **Question 5:** Neural Networks: Regularisation, Transfer Learning, and Interpretability

## How to Run the Notebooks

The project contains five Jupyter notebooks, one for each question. The recommended workflow is:

1. Clone the repository.
2. Create and activate a virtual environment.
3. Install the required packages.
4. Prepare the external dataset for Question 2.
5. Start JupyterLab.
6. Run the notebooks from the `notebooks/` folder.

### 1. Clone the Repository

```bash
git clone https://github.com/ozanerdogan/CENG463_Midterm.git
cd CENG463_Midterm
```

### 2. Create and Activate a Virtual Environment

On Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install the Required Packages

```bash
pip install -r requirements.txt
```

### 4. Prepare the External Dataset for Question 2

Most datasets are either downloaded automatically by the notebooks or loaded from standard Python libraries.

However, **Question 2** uses the Credit Card Fraud Detection dataset from Kaggle:

```text
mlg-ulb/creditcardfraud
```

Download `creditcard.csv` from:

```text
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud?resource=download
```

Then place it at:

```text
data/creditcard.csv
```

The large dataset file is not included in the repository because of size and licensing considerations.

### 5. Start JupyterLab

```bash
jupyter lab
```

Then open the notebooks from the `notebooks/` directory.

### 6. Recommended Notebook Execution Order

Run the notebooks in the following order:

```text
1. notebooks/q1_regression_ceng463.ipynb
2. notebooks/q2_classification_creditcard_ceng463.ipynb
3. notebooks/q3_dimensionality_ceng463.ipynb
4. notebooks/q4_clustering_ceng463.ipynb
5. notebooks/q5_neural_networks_cifar10_ceng463.ipynb
```

Each notebook is independent, but running them in this order follows the structure of the final report.

## Generated Outputs

The notebooks automatically save generated figures and tables under:

```text
outputs/figures/
outputs/tables/
```

These outputs are used in the report. Additional figures and complete tables may be available in the `outputs/` directory even if they are not all included in the condensed final report.

## Runtime Notes

Some notebooks may take longer to run depending on hardware:

- **Q2** uses the full Credit Card Fraud dataset and includes XGBoost, Random Forest, calibration, and resampling experiments.
- **Q3** includes t-SNE, UMAP, Kernel PCA, and autoencoder training.
- **Q5** trains neural networks on CIFAR-10 and may take significantly longer on CPU.

For faster execution, the notebooks use fixed random seeds and computationally manageable subsets where appropriate.

## Reproducibility

All notebooks use fixed random seeds where applicable. The code saves generated tables and figures to the `outputs/` directory. The final report summarises the most important results, while the notebooks and output files provide the full experimental details.
