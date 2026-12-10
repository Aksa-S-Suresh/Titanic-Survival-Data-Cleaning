# Titanic Survival Prediction – Data Cleaning Project

## 1. Project Overview

This project focuses on cleaning and preprocessing the Titanic dataset using Python. It is completed as part of an AI & Machine Learning internship assignment.

## 2. Objective

To understand data cleaning, missing value treatment, categorical encoding and data visualization using Python libraries.

## 3. Tools and Technologies

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 4. Dataset

**Dataset Name:** Titanic Dataset

**Source:** Kaggle – Titanic: Machine Learning from Disaster

**Dataset Used:** train.csv

## 5. Tasks Completed

1. Loaded the Titanic dataset using Pandas.
2. Explored the dataset using `info()` and `describe()`.
3. Identified and handled missing values using:
   - Mean imputation
   - Median imputation
   - Mode imputation
4. Encoded the Sex column using LabelEncoder.
5. Encoded the Embarked column using OneHotEncoder.
6. Visualized passenger age distribution using Matplotlib and Seaborn.
7. Exported the cleaned dataset as a CSV file.

## 6. Data Cleaning

- Age: Missing values handled using median imputation.
- Fare: Missing values handled using median imputation.
- Embarked: Missing values handled using mode imputation.
- Cabin: Removed due to a large number of missing values.
- Mean imputation: Demonstrated separately using the Age column.

## 7. Final Results

- Total records: 891
- Total columns: 13
- Remaining missing values: 0
- Categorical encoding: Completed
- Age distribution visualization: Completed
- Cleaned CSV export: Successful

## 8. Output Files

- `Titanic_Survival_Data_Cleaning.ipynb`
- `Titanic_Cleaned_Dataset.csv`

## 9. Conclusion

The Titanic dataset was successfully cleaned and preprocessed using Python. Missing values were handled using appropriate imputation techniques, categorical variables were encoded, and passenger age distribution was visualized. The final cleaned dataset was exported as a CSV file for further analysis and machine learning applications.

## 10. Project Repository

GitHub: https://github.com/Aksa-S-Suresh/Titanic-Survival-Data-Cleaning
