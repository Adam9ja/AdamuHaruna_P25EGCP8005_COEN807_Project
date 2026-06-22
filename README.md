# AdamuHaruna_P25EGCP8005_COEN807_Project
COEN807 term project on interpretable machine learning for early diabetes risk prediction using CDC health indicators.
# Interpretable Machine Learning for Early Diabetes Risk Prediction Using CDC Health Indicators

## Project Information

**Course:** COEN807 Term Project
**Project Title:** Machine Learning for Real-World Data Analytics
**Project Track:** Supervised Learning – Binary Classification
**Student Name:** Adamu Haruna Suleiman
**Student ID:** P25EGCP8005
**Department:** Computer Engineering
**Institution:** Ahmadu Bello University, Zaria

## Project Overview

This project presents an end-to-end supervised machine learning workflow for early diabetes risk prediction using the CDC Diabetes Health Indicators dataset. The project aims to develop an interpretable model that can classify individuals as diabetic or non-diabetic based on health-related indicators.

The work covers problem formulation, dataset acquisition, data cleaning, preprocessing, exploratory data analysis, model training, model comparison, threshold optimization, evaluation, interpretation, and reproducibility documentation.

The final model is intended to support early diabetes risk screening. It is not designed to replace clinical diagnosis.

## Problem Statement

Diabetes is a major public health concern that requires early detection and proper management. However, diabetes risk prediction can be challenging because health datasets are often imbalanced, with fewer diabetic cases than non-diabetic cases.

A model may achieve high Accuracy by correctly predicting many non-diabetic individuals, while still missing actual diabetic cases. For a screening task, this is a serious concern. Therefore, this project focuses on developing an interpretable machine learning model that balances prediction performance with clinical usefulness.

## Dataset Description

The dataset used in this project is the CDC Diabetes Health Indicators dataset, obtained from a credible public source.

The dataset contains health-related variables such as BMI, high blood pressure, high cholesterol, cholesterol check, smoking status, physical activity, general health, age, education, income, and healthcare access.

### Dataset Summary

| Item                      |           Value |
| ------------------------- | --------------: |
| Original records          |         253,680 |
| Original columns          |              22 |
| Duplicate records removed |          24,206 |
| Cleaned records           |         229,474 |
| Input features            |              21 |
| Target variable           | Diabetes_binary |

The target variable is `Diabetes_binary`, where:

* `0` represents non-diabetic individuals
* `1` represents diabetic individuals

## Project Workflow

The project followed the workflow below:

1. Dataset acquisition
2. Data cleaning and duplicate removal
3. Exploratory data analysis
4. Feature and target separation
5. Stratified train-test split
6. Model training and comparison
7. SMOTE imbalance-handling experiment
8. Threshold optimization
9. Final model evaluation
10. Model interpretation
11. Saving outputs, trained model, and documentation

## Machine Learning Models Implemented

The following machine learning models were implemented and compared:

* Logistic Regression
* Decision Tree
* Random Forest
* Gradient Boosting
* XGBoost
* SMOTE + Logistic Regression
* Threshold-Optimized Logistic Regression

## Evaluation Metrics

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* ROC-AUC
* Confusion Matrix
* Precision-Recall Curve

Accuracy was not used alone because the dataset is imbalanced. More emphasis was placed on Recall, F1-score, ROC-AUC, and confusion matrix interpretation.

## Final Selected Model

The final selected model was **Threshold-Optimized Logistic Regression** using a classification threshold of **0.60**.

### Final Model Performance

| Metric    |  Score |
| --------- | -----: |
| Accuracy  | 77.49% |
| Precision | 36.56% |
| Recall    | 64.20% |
| F1-score  | 46.59% |
| ROC-AUC   | 81.06% |

The model was selected because it achieved the highest F1-score while maintaining reasonable Recall and interpretability.

## Key Findings

The results showed that high Accuracy alone is not enough for diabetes risk screening. XGBoost and Gradient Boosting achieved higher Accuracy, but their Recall values for diabetic cases were very low. This means they missed many actual diabetic individuals.

The threshold-optimized Logistic Regression model provided a better balance between Precision and Recall and was easier to interpret.

Important predictors included:

* Cholesterol check
* High blood pressure
* High cholesterol
* General health
* Heart disease or attack
* Stroke
* Age
* Difficulty walking
* Healthcare access
* BMI

These features should be interpreted as statistical associations, not as direct causal effects.

## Repository Structure

```text
AdamuHaruna_P25EGCP8005_COEN807_Project
│
├── data
│   ├── cleaned_diabetes_dataset.csv
│   └── dataset_access_instruction.txt
│
├── models
│   └── final_optimized_logistic_regression_model.pkl
│
├── notebooks
│   └── P25EGCP8005_Adamu_Haruna_COEN807_Project.ipynb
│
├── outputs
│   ├── final_master_model_comparison.csv
│   ├── threshold_optimization_logistic_regression.csv
│   ├── final_confusion_matrix_values.csv
│   ├── final_classification_report.txt
│   ├── final_model_comparison_f1_score.png
│   ├── final_confusion_matrix_plot.png
│   ├── final_roc_curve.png
│   ├── final_precision_recall_curve.png
│   ├── final_feature_importance_plot.png
│   └── threshold_optimization_plot.png
│
├── presentation
│   └── P25EGCP8005_Adamu_Haruna_COEN807_Presentation.pptx
│
├── report
│   └── P25EGCP8005_Adamu_Haruna_COEN807_Project_Report.pdf
│
├── src
│   └── supporting source code files
│
├── README.md
└── requirements.txt
```

## How to Reproduce the Results

### Step 1: Clone the repository

```bash
git clone https://github.com/Adam9ja/AdamuHaruna_P25EGCP8005_COEN807_Project.git
```

### Step 2: Move into the project folder

```bash
cd AdamuHaruna_P25EGCP8005_COEN807_Project
```

### Step 3: Install required packages

```bash
pip install -r requirements.txt
```

### Step 4: Open the notebook

Open the notebook in the `notebooks` folder and run all cells from top to bottom.

### Step 5: Review outputs

The generated results, tables, figures, trained model, and evaluation outputs are saved in the `outputs` and `models` folders.

## Software Requirements

The project uses the following main Python libraries:

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn
* imbalanced-learn
* xgboost
* joblib

## Limitations

This project has some limitations:

* The dataset is based on survey responses and may contain self-reporting bias.
* The dataset does not include clinical biomarkers such as HbA1c, fasting blood glucose, insulin level, or family history.
* The dataset is based on United States health survey data, so the model may require local validation before use in Nigerian or African settings.
* The final model still produced false positives and false negatives, so it should not be used as a standalone diagnostic system.

## Ethical Consideration

The model should only be used as a decision-support tool for early risk screening. A positive prediction should be followed by proper clinical testing. The model should not replace medical professionals or clinical diagnosis.

## Future Work

Future work should include:

* Validation using Nigerian or African health data
* Inclusion of clinical biomarkers such as HbA1c and fasting blood glucose
* Deeper hyperparameter tuning
* Fairness assessment across age, sex, income, education, and healthcare access groups
* Deployment as a simple screening support application

## GitHub Repository

Repository link:
https://github.com/Adam9ja/AdamuHaruna_P25EGCP8005_COEN807_Project

## License

This project was developed for academic purposes as part of the COEN807 term project at Ahmadu Bello University, Zaria.
