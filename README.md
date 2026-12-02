# CS133-Project
CS 133 Health Analytics Class Project
# Predicting 30-Day Hospital Readmission for Diabetic Patients

## Project Overview

This project explores and predicts 30-day hospital readmission among diabetic patients.

The project includes:

- Data cleaning
- Exploratory data analysis
- Five data visualization questions
- An interactive Plotly visualization
- Three machine-learning models
- Hyperparameter tuning
- Stratified cross-validation
- Final test-set evaluation

## Dataset

The project uses the Diabetes 130-US Hospitals dataset from the UCI Machine Learning Repository.

The dataset contains 101,766 hospital encounters and information about:

- Patient age
- Hospital length of stay
- Previous hospital visits
- Number of medications
- Laboratory procedures
- HbA1c testing
- Diagnosis information
- Readmission status

The prediction target is whether a patient was readmitted within 30 days.

## Research Questions

1. Does readmission risk change with age?
2. Do longer hospital stays correspond to higher readmission rates?
3. Which numeric features are related to readmission?
4. Is HbA1c testing associated with readmission outcomes?
5. Do readmitted patients receive more medications?

## Data Cleaning

The data preparation process includes:

- Replacing question marks with missing values
- Removing patients who died or entered hospice
- Keeping one encounter per patient to prevent data leakage
- Converting age ranges into numeric midpoint values
- Creating a binary target variable for 30-day readmission
- Filling missing categorical values inside the modeling pipeline

The target variable is defined as:

- `1`: readmitted within 30 days
- `0`: not readmitted within 30 days

## Machine-Learning Models

The project compares three models:

1. Logistic regression
2. Random forest
3. Linear support vector machine

Logistic regression provides an interpretable linear baseline. Random forest can model nonlinear relationships and interactions. Linear SVM provides another linear model for comparison.

Because only about 9% of patients were readmitted within 30 days, all models use balanced class weights.

## Preprocessing

The preprocessing pipeline:

- Imputes missing numeric values using the median
- Scales numeric features
- Imputes missing categorical values using the most frequent category
- One-hot encodes categorical features

All preprocessing is included inside the machine-learning pipeline to help prevent data leakage.

## Train/Test Strategy

The data is divided using an 80/20 stratified train/test split.

Stratification keeps approximately the same percentage of readmitted patients in both sets.

The test set is kept separate and is used only for final evaluation.

## Cross-Validation and Hyperparameter Tuning

The project uses three-fold stratified cross-validation.

`GridSearchCV` tests different hyperparameter values, including:

- Different `C` values for logistic regression and linear SVM
- Different numbers of trees for random forest
- Different maximum tree depths for random forest

The best hyperparameters are selected using cross-validated ROC-AUC.

## Evaluation Metrics

The models are evaluated using:

- ROC-AUC
- Accuracy
- Precision
- Recall
- F1 score

Accuracy is not used as the only evaluation measure because the dataset is imbalanced. A model could achieve high accuracy by predicting that almost every patient would not be readmitted.

Recall is important because it measures how many of the patients who were actually readmitted were identified by the model.

## Interactive Visualization

The project includes an interactive Plotly line plot showing 30-day readmission rates by length of hospital stay.

Users can hover over the points to view the readmission rate for each hospital-stay length.

## Required Libraries

Install the required Python libraries using:

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn jupyter

