# Anti-Money Laundering Detection Using Machine Learning

**Author:** Nana Frimpong  
**Institution:** CUNY School of Professional Studies  
**Program:** M.S. in Data Science  
**Course:** DATA 698 — Master's Research Project  

## Project Overview

This research investigates whether incorporating historical account-level
behavioral features improves supervised machine learning detection of
simulated money laundering transactions compared with models that rely
exclusively on individual transaction characteristics.

The study evaluates Logistic Regression, Random Forest, and XGBoost
using chronological data partitioning, class imbalance management,
hyperparameter optimization, and SHAP explainability.

## Research Deliverables

- [Final Research Paper (PDF)](paper/final_assignment.pdf)
- [Interactive Research Presentation](https://zipperfish.github.io/aml-detection/)
- [Research Notebooks](notebooks/)
- [Experimental Results](reports/)
- [Research Paper Source](paper/final_assignment.qmd)

## Dataset

The project uses the HI-Small subset of the IBM Synthetic AML Dataset.

| Characteristic | Value |
|---|---:|
| Total transactions | 5,078,345 |
| Laundering transactions | 5,177 |
| Non-laundering transactions | 5,073,168 |
| Laundering prevalence | 0.102% |
| Unique bank-account pairs | 518,581 |
| Unique entities | 166,207 |
| Observation period | September 1–18, 2022 |

[Download the IBM Synthetic AML Dataset](https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml)

## Research Methodology

1. Data inspection and exploratory analysis
2. Data preprocessing and validation
3. Historical behavioral feature engineering
4. Chronological training, validation, and testing
5. Baseline and enhanced model comparison
6. Hyperparameter optimization
7. Distribution shift evaluation
8. SHAP model interpretability

### Feature Engineering

Two experimental configurations were evaluated:

- **Baseline:** 10 transaction-level predictors.
- **Enhanced:** 25 predictors, including 15 additional historical
  behavioral features.

Historical features include transaction frequency, average transaction
amounts, transaction recency, history availability, and previous
counterparty interactions.

Historical features were constructed using transactions recorded strictly
before the current transaction timestamp to prevent temporal data leakage.

## Key Results

### Optimized Primary Test Performance

| Model | Baseline AP | Enhanced AP | Enhanced F1 |
|---|---:|---:|---:|
| Logistic Regression | 0.0146 | 0.0347 | 0.0942 |
| Random Forest | 0.0669 | 0.4283 | 0.4246 |
| XGBoost | 0.0583 | 0.4756 | 0.4953 |

Historical behavioral features improved average precision and F1
across all three original models during primary testing.

### Operational Performance

The optimized enhanced XGBoost model achieved:

- Average precision: 0.4756
- Precision: 69.10%
- Recall: 38.60%
- F1-score: 0.4953
- 139.6% more detected positives than optimized baseline XGBoost
- 84.7% fewer false positives
- 56.6% fewer total alerts

Despite these improvements, the model missed 61.4% of positive
transactions. Optimized results are exploratory because the primary
test results had already been examined before tuning.

![Model Performance](reports/figures/comparative_model_performance.png)

![Hyperparameter Optimization](reports/figures/hyperparameter_optimization_average_precision.png)

## Model Explainability

SHAP analysis was used to investigate how historical and
transaction-level features influenced XGBoost predictions.

Historical behavioral features accounted for 63.17% of summed
mean absolute SHAP attributions in the global interpretation sample.

![Grouped SHAP Importance](reports/figures/shap/grouped_feature_importance.png)

SHAP interaction analysis also identified substantial interactions
between historical and transactional predictors.

## Technologies Used

- Python
- SQL
- DuckDB
- Pandas and NumPy
- Apache Parquet
- Scikit-learn
- XGBoost
- SHAP
- Matplotlib and Seaborn
- JupyterLab
- Quarto and Reveal.js
- Git, GitHub, and GitHub Pages
- Conda

## Repository Structure

```text
aml-detection/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── models/
├── reports/
│   └── figures/
├── paper/
├── presentation/
├── docs/
├── environment.yml
├── .gitignore
└── README.md
```

Raw datasets, processed datasets, and trained models are excluded
from version control.

## Reproducing the Analysis

Clone the repository:

```bash
git clone https://github.com/ZipperFish/aml-detection.git
cd aml-detection
```

Create and activate the Conda environment:

```bash
conda env create -f environment.yml
conda activate aml-detection
```

Create the local directories:

```bash
mkdir -p data/raw data/processed models
```

Download the HI-Small dataset and place the following files
inside `data/raw/`:

- HI-Small_Trans.csv
- HI-Small_accounts.csv
- HI-Small_Patterns.txt

Launch JupyterLab:

```bash
jupyter lab
```

Execute the research notebooks sequentially.

With Quarto installed, render the research paper and presentation:

```bash
quarto render paper/final_assignment.qmd --to pdf
quarto render presentation/final_presentation.qmd
```

## Limitations

- Synthetic rather than real-world financial data
- Extreme class imbalance
- Short observation period
- Significant temporal distribution shift
- Exploratory hyperparameter optimization
- Substantial remaining false negatives
- Limited external validation

The findings demonstrate the potential value of historical
behavioral features within a simulated environment, rather than
establishing effectiveness in real-world banking systems.

## References

The complete academic bibliography is available in the
[final research paper](paper/final_assignment.pdf).

## Author

Nana Frimpong  
M.S. Data Science  
CUNY School of Professional Studies