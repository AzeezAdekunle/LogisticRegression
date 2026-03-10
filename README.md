# Diabetes Prediction with Logistic Regression

## Project Overview

This project applies **Logistic Regression** to predict whether a patient has diabetes using diagnostic health measurements. The goal is to build a classification model that can identify individuals at risk of diabetes based on clinical features.

The analysis follows a full **data science workflow**, including data exploration, cleaning, model training, and evaluation.

## Dataset

The project uses the **Pima Indians Diabetes Dataset**, which contains medical data collected from female patients of Pima Indian heritage.

**Dataset characteristics**

* **Rows:** 768 patients
* **Features:** 8 predictor variables + 1 target variable
* **Target variable:** Diabetes outcome (0 = No diabetes, 1 = Diabetes)

### Features

* Pregnancies
* Glucose
* BloodPressure
* SkinThickness
* Insulin
* BMI (Body Mass Index)
* DiabetesPedigreeFunction
* Age
* Outcome (target variable)

## Project Objectives

* Explore the dataset using **Exploratory Data Analysis (EDA)**
* Clean and preprocess the data
* Handle **invalid values and missing data**
* Train a **Logistic Regression classification model**
* Evaluate model performance
* Address **class imbalance** in the dataset

## Project Workflow

1. Introduction
2. Import libraries and setup environment
3. Load the dataset
4. Exploratory Data Analysis (EDA)
5. Data cleaning and imputation
6. Model training with Logistic Regression
7. Model evaluation
8. Handling class imbalance
9. Conclusions and insights

## Data Cleaning

Some medical measurements in the dataset contain **invalid zero values** (e.g., BMI or blood pressure cannot realistically be zero).

Steps performed:

* Replace invalid zeros with **NaN**
* Impute missing values using the **median** of each feature
* Median was chosen because several variables are **skewed**

## Exploratory Data Analysis

EDA includes:

* Feature distribution plots
* Skewness analysis
* Identification of outliers
* Examination of **class imbalance**

Class distribution:

* No Diabetes: ~65%
* Diabetes: ~35%

## Model

The project uses **Logistic Regression**, a statistical classification model that estimates the probability that a data point belongs to a particular class.

The model predicts:

[
P(Y = 1 \mid X)
]

where:

* (Y) = diabetes outcome
* (X) = patient medical features

## Model Evaluation

Model performance is evaluated using:

* Accuracy
* Confusion Matrix
* Classification metrics (precision, recall, F1-score)

These metrics help assess how well the model distinguishes between diabetic and non-diabetic patients.

## Tools and Technologies

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib / Seaborn**
* **Scikit-learn**
* **Jupyter Notebook**

## Key Learning Outcomes

This project demonstrates:

* Practical implementation of **Logistic Regression**
* Handling **real-world messy medical data**
* Performing **EDA for classification problems**
* Addressing **class imbalance**
* Building an end-to-end machine learning workflow

## Author

**Azeez Adekunle**
Master’s Student in Statistics
University of Lagos

---

⭐ If you found this project helpful, feel free to explore the notebook and experiments.
