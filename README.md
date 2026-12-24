# Hospital Readmission Risk Prediction

## Project Overview

This project explores diabetes-related hospital readmission patterns and applies machine learning techniques to estimate the likelihood of readmission within 30 days.

It was completed as part of the AMDOR Analytics collaborative internship project, bringing together four technical tracks: Data Analytics, Data Science, Data Engineering, and AI Engineering.

The project uses the `diabetic_data.csv` dataset, containing **101,766 inpatient encounters, 49 features, and 71,518 unique patients**.

The objective is to develop a learning and research prototype that supports the analysis and estimation of 30-day readmission risk.

**Important:** This project is for educational and research purposes only. It is not a clinical decision-making tool.

## Business Problem

Hospital readmissions place additional demands on healthcare resources. Understanding patterns associated with readmission can help identify areas that may benefit from further investigation.

The central question addressed is:

*How can diabetes inpatient records be analysed and used to estimate 30-day readmission risk while communicating model findings responsibly?*

## Dataset Description

The dataset contains information relating to:

- Patient demographics
- Admission and discharge information
- Primary and secondary diagnoses
- Length of hospital stay
- Laboratory and procedure counts
- Medication information
- Previous healthcare utilisation
- Readmission status

### Target Variable

The original `readmitted` variable contains three categories:

| Original value | Interpretation |
|---|---|
| `<30` | Readmitted within 30 days |
| `>30` | Readmitted after 30 days |
| `NO` | No recorded readmission |

For binary classification:

- `<30` is mapped to **1 (Positive)**.
- `>30` and `NO` are mapped to **0 (Negative)**.

The positive class represents approximately 11.2% of encounters, making class imbalance an important consideration.

## Project Workflow

1. **Data Understanding:** Examining dataset structure, variables, distributions, and data quality.
2. **Data Cleaning:** Handling missing-value markers, reviewing missingness, and preparing relevant features.
3. **Target Definition:** Creating a binary 30-day readmission outcome.
4. **Feature Preparation:** Identifying numerical and categorical variables and applying appropriate preprocessing.
5. **Patient-Aware Data Splitting:** Grouping records by patient to prevent encounters belonging to the same patient from appearing in both training and evaluation partitions.
6. **Model Development:** Establishing a baseline and developing classification models.
7. **Model Evaluation:** Assessing performance with appropriate classification metrics.
8. **Interpretation:** Reviewing model behaviour, limitations, and responsible use of predictions.

## Machine Learning Approach

The modelling work considers:

- Baseline classification
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost, where included in the final experiment

Preprocessing includes numerical imputation and scaling, alongside categorical imputation and encoding, as appropriate to the model.

### Evaluation Metrics

Because the target classes are imbalanced, accuracy alone is insufficient.

The evaluation considers:

- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- Precision-Recall Curve

Threshold selection and the trade-off between false positives and false negatives are also important considerations.

## Visualisation
### Exploratory Data Analysis

The project explored patterns in hospital readmission outcomes and patient healthcare utilisation through the following analyses:

- **Readmission Outcome Distribution:** Examined the distribution of patients readmitted within 30 days against those not readmitted within 30 days.
- **Missing Values Analysis:** Identified missing values and assessed their distribution across dataset features.
- **Readmission Rate by Age Group:** Compared 30-day readmission rates across patient age categories.
- **Readmission Rate by Length of Stay:** Examined the relationship between hospitalisation duration and 30-day readmission rates.
- **Readmission Rate by Prior Healthcare Utilisation:** Investigated readmission patterns based on previous inpatient, emergency and outpatient visits.

- ![Readmission Outcome Distribution](reports/figures/readmission_distribution.png)
- ![Missing Values Analysis](reports/figures/missing_values.png)
- ![Readmission Rate by Age Group](reports/figures/readmission_by_age.png)
- ![Readmission Rate by Length of Stay](reports/figures/readmission_by_length_of_stay.png)
- ![Readmission Rate by Prior Healthcare Utilisation](reports/figures/readmission_by_prior_utilisation.png)

### Model Evaluation

- ![Model Performance Comparison](reports/figures/model_comparison.png)
- ![ROC Curve](reports/figures/roc_curve.png)
- ![Precision-Recall Curve](reports/figures/precision_recall_curve.png)
- ![Confusion Matrix](reports/figures/confusion_matrix.png)
- ![Feature Importance](reports/figures/feature_importance.png)


## Responsible Machine Learning Considerations

- Patient identifiers are used for grouping, not as predictive features.
- Patient-aware splitting helps reduce information leakage between training and evaluation data.
- The original target definition is preserved and documented.
- Class imbalance is considered during evaluation.
- Model performance is not judged by accuracy alone.
- Feature importance and associations are not interpreted as proof of causation.
- Predictions should not replace professional clinical judgement.
- Further validation, calibration, and fairness assessment are necessary before any real-world application.

## Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook
- Git and GitHub

## Collaborative Project Contributions

The project was developed through collaboration across four technical tracks:

- **Data Analytics:** KPI analysis, exploratory analysis, dashboard development, and communicating insights.
- **Data Science:** Target and feature specification, model development, patient-aware validation, model evaluation, and interpretation.
- **Data Engineering:** Data ingestion, cleaning, validation, and preparation of the shared dataset.
- **AI Engineering:** API development, model integration, application interface, input validation, and documentation.

## Limitations

- The dataset does not provide separate readmission dates for calculating elapsed days independently.
- The target is based on the supplied readmission label.
- Historical associations do not establish causation.
- The model requires further validation on independent and more recent data.
- The prototype is not intended for clinical deployment.

## Recommendations

Based on the development and evaluation of the Hospital Readmission Risk Prediction model, the following recommendations are proposed for improving the model's reliability, interpretability and potential practical application.

### 1. Improve Model Performance Through Further Evaluation
Further experiments should be conducted with suitable classification algorithms and hyperparameter tuning to identify opportunities for improving predictive performance. Model selection should consider precision, recall, F1-score, ROC-AUC and the confusion matrix rather than relying on accuracy alone, particularly because the dataset has an imbalanced target distribution.

### 2. Review and Optimise the Classification Threshold
The classification threshold should be reviewed using validation results and the intended operational requirements. The current 16% follow-up threshold should be treated as a configurable prototype setting, not a clinically established cut-off. Further evaluation should examine the trade-off between false negatives and false positives before any real-world use.

### 3. Strengthen Model Validation
Future model development should include robust patient-level validation to prevent encounters belonging to the same patient from appearing in both training and evaluation datasets. Where suitable data become available, external validation using records from other hospitals or a different time period should also be conducted to assess how well the model generalises.

### 4. Improve Model Interpretability
The prediction system should provide understandable explanations of the factors contributing to an individual's estimated readmission risk. Explainability methods can help users understand model behaviour, identify influential features and assess whether predictions are consistent with the available patient information.

### 5. Assess Model Calibration and Reliability
The predicted probabilities should be assessed to determine how closely estimated readmission risks correspond to observed outcomes. Calibration should be reviewed periodically, and the model should be recalibrated if necessary when evaluated on new and representative data.

### 6. Evaluate Performance Across Patient Groups
The model should be evaluated across relevant patient subgroups, including age groups and other available demographic or clinical categories. This will help identify differences in predictive performance and potential disparities that may require further investigation.

### 7. Establish Continuous Monitoring and Model Maintenance
If the prototype is developed further, a monitoring process should be introduced to track predictive performance, changes in input data and possible model drift. Model versions, configuration settings, thresholds and evaluation results should be documented to support reproducibility and controlled updates.

### 8. Conduct Further Clinical Validation Before Deployment
Before the model can be considered for use in a healthcare environment, it requires independent clinical evaluation, appropriate governance, data protection safeguards and assessment by qualified healthcare professionals. Predictions should support further assessment rather than replace clinical judgement.

### Future Development

Future work should focus on validating the model with more recent and diverse hospital data, improving probability calibration, evaluating its performance in different healthcare settings and integrating it into a properly governed clinical workflow only after the necessary validation and approvals.

## Conclusion

This project demonstrates how healthcare data can be prepared, analysed, and used to develop a machine learning prototype for estimating hospital readmission risk.

It also highlights the importance of patient-aware validation, appropriate evaluation metrics, cross-functional collaboration, and responsible communication of predictive results.

## Disclaimer

This project is strictly for educational and research purposes. It does not provide medical advice, diagnosis, or treatment recommendations.
