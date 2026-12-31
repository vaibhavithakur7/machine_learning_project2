# What Will The Medical Bill Be? Insurance Cost Prediction

**PDF Report:** [insurance_report.pdf](insurance_report.pdf) | **[Dataset on Kaggle](https://www.kaggle.com/datasets/mirichoi0218/insurance)**

## Overview
This project uses machine learning to predict a person’s medical insurance charges from a few personal details.

## Goal
Estimate the charge amount and find what drives it. This is a regression problem.

## Dataset
1,338 records and 7 columns: age, sex, BMI, children, smoker, region and charges.

## Steps
1. Loaded the data, checked for missing values and removed 1 duplicate row.
2. Compared charges by smoking status and age.
3. Scaled numeric columns and one-hot encoded text columns.
4. Split the data into 80% training and 20% testing.
5. Compared Linear Regression, Random Forest and Gradient Boosting using 5-fold cross-validation.
6. Evaluated on the test set with R squared, MAE and RMSE.
7. Checked which features matter most with permutation importance.

## Results on the test set
|Model|r2|mae|rmse|
|---|---|---|---|
|Linear Regression|0.807|4177.046|5956.343|
|Random Forest|0.898|2457.552|4331.619|
|Gradient Boosting|0.9|2507.892|4277.42|

## Insights
- Smokers average $32,050 in charges and non-smokers $8,441, about 3.8 times as much.
- Smoking is the strongest signal, followed by BMI and age.
- Gradient Boosting was chosen by cross-validation: R squared 0.900 and average error $2,508.

## Recommendations
- Collect more details, such as medical history, before relying on predictions.
- Test the model on new data before any real use.

## Tools
Python, pandas, Matplotlib, scikit-learn, Jupyter Notebook.

## Files
- `insurance_analysis.ipynb`: code, charts and model evaluation
- `insurance.csv`: dataset
- `requirements.txt`: libraries

## How to run
1. `pip install -r requirements.txt`
2. `jupyter notebook insurance_analysis.ipynb`, then choose Run All.

## Limitations
This is a small sample dataset. The model is for learning, not for real insurance pricing.

## Author
Vaibhavi Thakur
