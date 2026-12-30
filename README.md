# Fuzzy Shuttle Landing Classification

A categorical membership-based classification approach for shuttle landing decisions using fuzzy-inspired membership scoring, Leave-One-Out Cross-Validation (LOOCV), and threshold sensitivity analysis.

## Overview

This project explores a classification approach for determining whether automatic landing (AUTO) or manual landing (NOAUTO) is preferable under different shuttle landing conditions.

The analysis uses the Shuttle Landing Control dataset from the UCI Machine Learning Repository. A categorical membership-based classifier is implemented to evaluate relationships between landing conditions and the recommended control mode.

The model also incorporates a REVIEW option to abstain from making a classification when the prediction confidence does not satisfy the specified threshold.

**This project is intended for academic exploration and machine learning practice. It is not designed or validated for real aircraft or spacecraft flight control.**

## Dataset

Source: [UCI Machine Learning Repository: Shuttle Landing Control](https://archive.ics.uci.edu/dataset/88/shuttle%2Blanding%2Bcontrol)

Dataset characteristics:

- Observations: 15
- Features: 6
- Target variable: CLASS
- Feature type: Categorical
- Classification task: Binary classification

### Features

| Feature | Description |
|---|---|
| STABILITY | Stability condition |
| ERROR | Error condition |
| SIGN | Sign condition |
| WIND | Wind direction |
| MAGNITUDE | Wind magnitude |
| VISIBILITY | Visibility condition |
| CLASS | AUTO or NOAUTO |

The dataset contains unavailable feature values, represented by `*` in the working data.

The original dataset is not included in this repository. Please obtain it from the original UCI source and follow its attribution and usage requirements.

Dataset citation:

Shuttle Landing Control [Dataset]. (1988). UCI Machine Learning Repository. https://doi.org/10.24432/C57S34.

## Methodology

The project follows these analytical stages:

1. Data loading and validation.
2. Data preprocessing and missing-value inspection.
3. Exploratory Data Analysis (EDA).
4. Categorical membership calculation.
5. Membership aggregation and classification.
6. REVIEW decision based on confidence thresholds.
7. Leave-One-Out Cross-Validation.
8. Performance evaluation.
9. Threshold sensitivity analysis.
10. Result interpretation and reporting.

### Classification Approach

The classifier uses categorical membership scores to represent the compatibility between observed feature categories and target classes.

The membership scores are aggregated to obtain class scores. A confidence threshold determines whether the model produces an AUTO or NOAUTO prediction, or abstains by assigning REVIEW.

The implementation is described as a categorical membership-based classifier. It should not be interpreted as a conventional Mamdani or Sugeno fuzzy inference system.

## Model Evaluation

The evaluation uses Leave-One-Out Cross-Validation (LOOCV).

Performance metrics include:

- Accuracy
- Balanced Accuracy
- Macro Precision
- Macro Recall
- Macro F1-Score
- Confusion Matrix
- Coverage
- Selective Accuracy
- REVIEW frequency

Threshold sensitivity analysis is also performed to examine the relationship between classification coverage and selective accuracy.

The notebook reports the results of the primary configuration separately from alternative configurations. This distinction is important because changes in aggregation or threshold settings can affect classification outcomes.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
fuzzy-shuttle-landing-classification/
│
├── notebooks/
│   └── fuzzy_shuttle_landing_classification.ipynb
│
├── README.md
├── LICENSE
└── .gitignore
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/fuzzy-shuttle-landing-classification.git

cd fuzzy-shuttle-landing-classification
```

### 2. Install dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 3. Obtain the dataset

Download the Shuttle Landing Control dataset from the UCI Machine Learning Repository.

Place the dataset in the location expected by the notebook configuration.

### 4. Run the notebook

```bash
jupyter notebook
```

Open the notebook inside the `notebooks/` directory and execute the cells sequentially.

## Limitations

Several limitations should be considered:

- The dataset contains only 15 observations.
- The small sample size limits the reliability of generalization estimates.
- Missing feature values may reduce the available classification information.
- LOOCV results should be interpreted cautiously.
- Classification performance depends on the selected membership aggregation and confidence threshold.
- A REVIEW prediction indicates that the model abstains from making a decision under the specified threshold.

The results represent an academic analysis of a small categorical dataset, not evidence of operational safety or real-world flight-control capability.

## License

The source code in this repository is distributed under the MIT License.

The dataset remains subject to the terms and attribution requirements of its original source.

## Author

Safira Salsabila

Applied Statistics and Computational Studies

Research interests: Statistical Learning, Machine Learning, and Data-Driven Modeling.
