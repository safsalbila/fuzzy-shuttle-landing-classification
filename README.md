# Fuzzy Shuttle Landing Classification

A fuzzy-inspired categorical classification framework for shuttle landing decision analysis using membership-based scoring, Laplace smoothing, Leave-One-Out Cross-Validation (LOOCV), and threshold sensitivity analysis.

## Overview

This project investigates a categorical membership-based classification approach for analyzing shuttle landing decisions under different landing conditions.

The objective is to classify whether automatic landing (AUTO) or manual landing (NOAUTO) is indicated based on six categorical input features.

The analysis uses the Shuttle Landing Control dataset from the UCI Machine Learning Repository.

The proposed classifier estimates class-specific categorical membership scores using Laplace smoothing. Individual feature scores are aggregated using geometric aggregation to obtain relative class scores.

A confidence-based abstention mechanism is incorporated to prevent the model from forcing a classification when the highest relative score does not satisfy the predefined confidence threshold. Such observations are assigned a REVIEW label.

The evaluation framework includes:

- Leave-One-Out Cross-Validation (LOOCV).
- Categorical Naive Bayes comparison.
- Majority class baseline comparison.
- Classification performance evaluation.
- Rule coverage and conflict analysis.
- Threshold sensitivity analysis.
- Selective classification evaluation.

**This project is intended for academic research and machine learning experimentation. It is not designed, validated, or intended for real-world aircraft or spacecraft flight-control applications.**

## Dataset

**Source:** [UCI Machine Learning Repository: Shuttle Landing Control](https://archive.ics.uci.edu/dataset/88/shuttle%2Blanding%2Bcontrol)

### Dataset Characteristics

| Property | Description |
|---|---|
| Observations | 15 |
| Predictor Features | 6 |
| Target Variable | CLASS |
| Feature Type | Categorical |
| Target Classes | AUTO, NOAUTO |
| Classification Type | Binary Classification |

### Features Description

| Feature | Description |
|---|---|
| STABILITY | Stability condition |
| ERROR | Error condition |
| SIGN | Error sign condition |
| WIND | Wind direction |
| MAGNITUDE | Wind magnitude |
| VISIBILITY | Visibility condition |
| CLASS | Target classification: AUTO or NOAUTO |

The original dataset uses numerical codes to represent categorical values. These codes are mapped to their corresponding category labels during preprocessing.

The `*` symbol represents an unspecified condition or don't-care value. It is not treated as an ordinary categorical observation or automatically imputed.

The dataset consists of 15 decision rules rather than 15 independent real-world landing events. This distinction is important when interpreting the analysis and evaluation results.

### Dataset Citation

Shuttle Landing Control [Dataset]. (1988). UCI Machine Learning Repository. https://doi.org/10.24432/C57S34

## Methodology

The analytical workflow consists of the following stages:

### 1. Data Loading and Validation

The dataset is loaded from a `.data` file or a ZIP archive.

The notebook performs:
- File validation.
- Column structure verification.
- Dataset integrity checking using SHA-256.
- Data type inspection.
- Dataset dimension verification.

### 2. Data Preprocessing

Numerical category codes are converted into descriptive categorical labels.

The preprocessing stage also checks:
- Invalid category codes.
- Missing or unspecified values.
- Target class consistency.
- Feature category definitions.

### 3. Exploratory Data Analysis

Exploratory analysis examines:
- Target class distribution.
- Categorical feature characteristics.
- Feature distribution across target classes.
- The proportion of don't-care values.

The descriptive analysis is interpreted within the context of the 15 available decision rules.

### 4. Data Quality and Rule Structure Audit

The notebook examines duplicate observations, conflicting labels, rare categories, and rule coverage.

Since `*` represents a don't-care condition, each dataset row can match multiple concrete feature combinations.

The notebook enumerates all possible combinations defined by the categorical feature schema to evaluate:

- Total possible combinations.
- Covered combinations.
- Overlapping rule coverage.
- Conflicting class assignments.
- Exclusively covered rules.

This enumeration is used for structural auditing rather than generating additional training observations.

### 5. Fuzzy-Inspired Categorical Membership Classification

The primary classifier uses categorical membership-based scoring.

For each feature category, class-specific membership values are estimated from the training data using Laplace smoothing.

The smoothed categorical probability is calculated as:

\[
P(v|c,f)=
\frac{N(v,c,f)+\alpha}
{N(c,f)+\alpha K_f}
\]

Where:

- \(v\) represents a categorical value.
- \(c\) represents a target class.
- \(f\) represents a feature.
- \(N(v,c,f)\) is the frequency of category \(v\) in class \(c\).
- \(N(c,f)\) is the number of observed values for feature \(f\) in class \(c\).
- \(K_f\) is the number of valid categories for feature \(f\).
- \(\alpha\) is the Laplace smoothing parameter.

The notebook uses:

\[
\alpha=1.0
\]

The membership score is normalized against the maximum class-specific smoothed probability:

\[
\mu(v,c,f)=
\frac{P(v|c,f)}
{\max_j P(v|j,f)}
\]

Individual membership scores are combined using geometric aggregation:

\[
S_c=
\exp\left(
\frac{1}{m}
\sum_{f \in F_{\mathrm{observed}}}
\log \mu(v_f,c,f)
\right)
\]

Where \(m\) is the number of usable features.

The resulting class scores are normalized into relative scores to compare the candidate classes.

The highest relative score determines the raw class prediction.

**Important methodological clarification:** This implementation is a fuzzy-inspired categorical membership-based classifier. It does not implement a conventional Mamdani or Sugeno fuzzy inference system, and it does not perform conventional defuzzification. The term fuzzy-inspired describes its membership-based scoring mechanism.

### 6. Confidence-Based REVIEW Mechanism

The classifier incorporates a selective classification mechanism.

The primary confidence threshold is:

\[
t=0.60
\]

The classification procedure is:

- Assign AUTO when AUTO has the highest relative score and the confidence threshold is satisfied.
- Assign NOAUTO when NOAUTO has the highest relative score and the confidence threshold is satisfied.
- Assign REVIEW when the highest relative score is below the threshold.
- Assign REVIEW when no usable feature evidence is available and class priors are not enabled.

The REVIEW category represents model abstention rather than an additional target class.

The relative score is not a calibrated probability.

### 7. Model Evaluation and Comparison

The primary model is evaluated using Leave-One-Out Cross-Validation.

Each iteration uses 14 observations for training and one observation for validation. The process is repeated until all 15 observations have been evaluated once.

Three classification approaches are compared:

| Model | Description |
|---|---|
| Fuzzy Categorical | Membership-based scoring with geometric aggregation |
| Categorical Naive Bayes | Categorical probabilistic classification |
| Majority Baseline | Prediction using the majority class in each training fold |

The Categorical Naive Bayes model uses fold-specific categorical encoding to prevent information leakage from validation observations.

### 8. Performance Metrics

The following evaluation metrics are calculated:

- Accuracy.
- Balanced Accuracy.
- Macro Precision.
- Macro Recall.
- Macro F1-Score.
- Confusion Matrix.
- Wilson 95% Confidence Interval for accuracy.

For the selective classification component, additional metrics are calculated:

- Coverage.
- Selective Accuracy.
- Selective Balanced Accuracy.
- REVIEW Frequency.

Selective accuracy is calculated only from observations that receive AUTO or NOAUTO predictions. It is undefined when all observations receive REVIEW.

### 9. Threshold Sensitivity Analysis

The notebook investigates the effect of different confidence thresholds:

\[
t \in \{0.50,0.55,0.60,0.65,0.70\}
\]

The analysis examines the relationship between:

- Classification coverage.
- Selective accuracy.
- Number of REVIEW predictions.
- Prediction distribution.

A threshold grid from 0.50 to 0.70 is also used to visualize the changes in classification behavior.

The primary threshold remains 0.60. Alternative thresholds are reported as sensitivity experiments and are not used to retrospectively replace the primary configuration.

### 10. Membership and Aggregation Sensitivity

Four configurations are evaluated using LOOCV:

1. Geometric aggregation without class prior.
2. Geometric aggregation with class prior.
3. Product aggregation without class prior.
4. Product aggregation with class prior.

This comparison investigates how aggregation strategies and class priors affect raw classification performance and selective classification coverage.

### 11. Result Interpretation and Simulation

The final stages include:
- Identifying categorical patterns with the largest differences between target classes.
- Examining membership scores.
- Reviewing classification errors.
- Interpreting model comparison results.
- Demonstrating prediction on one user-defined condition.

The simulation is intended to demonstrate model behavior and is not an operational landing recommendation.

## Experimental Results

The primary LOOCV configuration produces the following results:

| Model | Accuracy | Balanced Accuracy | Macro F1 |
|---|---:|---:|---:|
| Majority Baseline | 0.600 | 0.500 | 0.375 |
| Categorical Naive Bayes | 0.800 | 0.778 | 0.785 |
| Fuzzy Categorical | 0.733 | 0.667 | 0.659 |

### Selective Classification Results

At the primary confidence threshold of 0.60:

| Metric | Result |
|---|---:|
| Confidence Threshold | 0.60 |
| Accepted Predictions | 0 |
| REVIEW Predictions | 15 |
| Coverage | 0.000 |
| Selective Accuracy | Undefined |
| Highest LOOCV Relative Score | 0.592 |

All 15 validation observations receive REVIEW because their highest relative class scores do not reach the predefined threshold.

Therefore, the raw classification metrics should not be interpreted as the performance of an operational decision system.

### Interpretation

The fuzzy categorical classifier achieves a Macro F1-score of 0.659, which is higher than the majority baseline but lower than Categorical Naive Bayes.

However, the primary fuzzy configuration produces zero classification coverage at the selected threshold.

These results indicate that the classifier can generate comparative class scores, but its confidence-based decision mechanism does not accept any validation observations under the primary configuration.

The results should be interpreted cautiously because of the extremely limited dataset size.

## Output Files

The notebook automatically exports the analysis results into the `autolanding_outputs/` directory.

| File | Description |
|---|---|
| `cleaned_data.csv` | Preprocessed categorical dataset. |
| `loocv_predictions.csv` | LOOCV predictions, class scores, and REVIEW information. |
| `model_comparison_metrics.csv` | Performance comparison between the three classification approaches. |
| `sensitivity_variants.csv` | Results from alternative aggregation and prior configurations. |
| `sensitivity_threshold.csv` | Classification results across different confidence thresholds. |
| `fuzzy_membership_full_data.csv` | Membership scores estimated using the complete dataset for descriptive inspection. |
| `missing_value_audit.csv` | Missing and don't-care value audit. |
| `rule_coverage_audit.csv` | Rule coverage, overlap, and exclusivity information. |
| `run_summary.json` | Experimental configuration, software versions, and evaluation summary. |

## Repository Structure

```text
fuzzy-shuttle-landing-classification/
│
├── notebooks/
│   └── Fuzzy_Autolanding_Classification_Final.ipynb
│
├── autolanding_outputs/
│   ├── cleaned_data.csv
│   ├── loocv_predictions.csv
│   ├── model_comparison_metrics.csv
│   ├── sensitivity_variants.csv
│   ├── sensitivity_threshold.csv
│   ├── fuzzy_membership_full_data.csv
│   ├── missing_value_audit.csv
│   ├── rule_coverage_audit.csv
│   └── run_summary.json
│
├── README.md
├── LICENSE
└── .gitignore
```

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/safsabila/fuzzy-shuttle-landing-classification.git

cd fuzzy-shuttle-landing-classification
```

### 2. Install Dependencies

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

### 3. Obtain the Dataset

Download the Shuttle Landing Control dataset from the UCI Machine Learning Repository.

The notebook supports either the original `.data` file or a ZIP archive containing the file `shuttle-landing-control.data`.

Place the dataset in the repository root or inside a `data/` directory.

Alternatively, run the notebook in Google Colab and upload the dataset when prompted.

### 4. Run the Notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/Fuzzy_Autolanding_Classification_Final.ipynb
```

Execute the cells sequentially.

The notebook automatically creates the `autolanding_outputs/` directory and exports the analysis results after execution.

## Limitations

Several limitations must be considered:

1. **Small Dataset:** The dataset contains only 15 decision rules. This limits the reliability of performance estimates.

2. **Rule-Based Data Structure:** Each observation represents a decision rule rather than an independent real-world landing event.

3. **Don't-Care Values:** The `*` symbol represents unspecified conditions. The primary fuzzy classifier excludes these values from membership scoring.

4. **Categorical Membership Assumptions:** The model evaluates feature categories separately and does not explicitly model interactions between combinations of features.

5. **Unseen Categories:** Rare categories may not appear in a particular training fold, resulting in unavailable membership evidence for the corresponding validation feature.

6. **LOOCV Uncertainty:** LOOCV provides a systematic evaluation for the available observations, but the resulting estimates remain highly uncertain because of the small sample size.

7. **Threshold Dependence:** The primary threshold produces zero coverage. Alternative thresholds are exploratory and should not be selected retrospectively based on the same validation results.

8. **Uncalibrated Scores:** Relative class scores should not be interpreted as calibrated probabilities or measures of operational risk.

9. **No External Validation:** The model has not been validated using independent landing data, real sensor measurements, or expert-verified operational outcomes.

The project should therefore be regarded as an exploratory classification study rather than a validated flight-control decision system.

## License

The source code in this repository is distributed under the MIT License.

The original dataset remains subject to the terms and attribution requirements of the UCI Machine Learning Repository.

## Author

**Safira Khoirulanisa Salsabila**

Applied Statistics and Computational Studies

Research Interests: Statistical Learning, Machine Learning, and Data-Driven Modeling.
