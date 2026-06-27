# Breast Cancer Classification using Machine Learning

## Project Overview

This project aims to classify breast cancer tumors as either **Benign (B)** or **Malignant (M)** using machine learning techniques. A complete machine learning pipeline was implemented, including data cleaning, exploratory data analysis, preprocessing, class balancing, model training, and model evaluation.

---

## Dataset Information

The dataset contains diagnostic measurements computed from digitized images of breast mass cell nuclei.

- Total samples: **569**
- Features: **30 numerical features**
- Target variable: **diagnosis**
  - **M**: Malignant
  - **B**: Benign

---

## Data Cleaning

The following preprocessing steps were performed:

- Removed unnecessary columns:
  - `id`
  - `Unnamed: 32`
- Checked for missing values
- Checked for duplicate records
- Investigated potential outliers using the IQR method

---

## Exploratory Data Analysis (EDA)

Exploratory data analysis was performed to understand:

- Feature distributions
- Relationships between variables
- Correlations among features
- Class distribution

Several visualizations were used to extract meaningful insights from the dataset.

---

## Data Preprocessing

The following preprocessing techniques were applied:

- Encoded the target variable (`diagnosis`)
- Applied **StandardScaler** to numerical features
- Applied **SMOTE** to balance the dataset and address class imbalance

---

## Machine Learning Models

Multiple classification models were trained and evaluated, including:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- XGBoost
- Other classification algorithms

---

## Model Evaluation

Model performance was evaluated using:

- Accuracy Score
- Classification Report
- ROC Curve Analysis

---

## Results

Among all evaluated models, **Random Forest** and **XGBoost** achieved the best performance, reaching approximately **98% accuracy** on the test dataset.

These ensemble learning methods demonstrated excellent capability in distinguishing between benign and malignant tumors.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- XGBoost

---

## Conclusion

A complete machine learning workflow was successfully implemented for breast cancer classification.

The results indicate that ensemble-based methods, particularly **Random Forest** and **XGBoost**, provide highly accurate predictions when combined with proper preprocessing, feature scaling, and class balancing techniques.
