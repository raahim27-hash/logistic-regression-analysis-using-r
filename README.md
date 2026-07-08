# 🚗 Logistic Regression Analysis for Auto Insurance Claims Using R

This repository contains my **Module 5 Logistic Regression Analysis Assignment** completed in **R** as part of the **DTSC 560 – Data Science for Business** course. The project focuses on developing and evaluating logistic regression models to predict the probability of automobile insurance claims based on customer characteristics.

---

## 📋 Project Overview

The objective of this project is to build a predictive model that estimates the likelihood of an auto insurance customer filing an insurance claim. Multiple logistic regression models are developed and evaluated using both the original and oversampled training datasets.

The analysis follows a complete machine learning workflow, including data preparation, model training, performance evaluation, class imbalance handling, and prediction on unseen customer data.

---

## 🎯 Business Problem

An automobile insurance company wants to identify customers who are most likely to submit insurance claims. Accurate prediction enables the company to:

- Improve risk assessment
- Optimize premium pricing
- Enhance underwriting decisions
- Support proactive customer management
- Reduce financial risk

---

## 📊 Dataset

### Primary Dataset
**File:** `insurance.csv`

The dataset contains information for **7,232 automobile insurance customers** with demographic, financial, driving history, and vehicle-related variables.

### Prediction Dataset
**File:** `insurance_predictions.csv`

Contains data for **10 new customers** used to generate predicted claim probabilities.

---

## 🧾 Variables Used

### Target Variable

- **CLAIM** – Whether the customer made a recent insurance claim
  - 0 = No
  - 1 = Yes

### Predictor Variables

- KIDSDRIV
- AGE
- HOMEKIDS
- INCOME
- HOMEOWN
- MSTATUS
- GENDER
- EDUCATION
- TRAVTIME
- CAR_USE
- BLUEBOOK
- TWC
- RED_CAR
- CLM_BEF
- REVOKED
- MVR_PTS
- CAR_AGE
- URBANICITY

---

## 🔍 Project Workflow

### 1. Exploratory Data Analysis

- Summary statistics
- Claim distribution
- Class balance inspection

---

### 2. Data Partitioning

Dataset split using:

- Training Set (60%)
- Validation Set (20%)
- Test Set (20%)

Random seed:

```r
set.seed(42)
```

---

### 3. Logistic Regression Model

Model built using all predictor variables:

```r
glm(
    CLAIM ~ .,
    family = binomial,
    data = training
)
```

---

### 4. Model Evaluation

Performance metrics include:

- Confusion Matrix
- Accuracy
- Sensitivity (Recall)
- ROC Curve
- Area Under the Curve (AUC)

---

### 5. Handling Class Imbalance

Applied **Oversampling** on the training data to improve sensitivity.

A second logistic regression model was trained using the balanced dataset.

---

### 6. Model Comparison

The original and oversampled models were compared using:

- Accuracy
- Sensitivity
- ROC Curve
- AUC

---

### 7. Final Model Testing

The selected model was evaluated on the independent test dataset.

---

### 8. Predicting New Customers

The final model generated claim probability predictions for ten previously unseen customers.

---

## 📈 Machine Learning Concepts Demonstrated

- Binary Classification
- Logistic Regression
- Odds Ratios
- Probability Prediction
- Training / Validation / Test Split
- Oversampling
- ROC Analysis
- AUC Evaluation
- Confusion Matrix
- Model Performance Comparison

---

## 🛠️ Technologies Used

- R
- RStudio

### Main Packages

- caret
- ROSE
- pROC
- dplyr
- ggplot2

---

## 📂 Repository Structure

```
logistic-regression-insurance-analysis/
│
├── Module5_Assignment.Rmd
├── Module5_Assignment.html
├── insurance.csv
├── insurance_predictions.csv
├── README.md
└── .gitignore
```

---

## 📊 Evaluation Metrics

The project evaluates classification performance using:

- Accuracy
- Sensitivity (Recall)
- ROC Curve
- Area Under the ROC Curve (AUC)
- Confusion Matrix

---

## 🚀 Skills Demonstrated

- Logistic Regression Modeling
- Classification Analysis
- Data Partitioning
- Feature Analysis
- Probability Estimation
- Model Evaluation
- Handling Imbalanced Data
- Business Analytics
- Predictive Modeling in R

---

## ▶️ Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/raahim27-hash/logistic-regression-insurance-analysis.git
```

### 2. Open the project in RStudio

Open the `.Rmd` or `.R` file.

### 3. Install required packages

```r
install.packages(c(
  "caret",
  "ROSE",
  "pROC",
  "ggplot2",
  "dplyr"
))
```

### 4. Run the notebook

Execute the notebook to:

- Train logistic regression models
- Evaluate model performance
- Compare original and oversampled models
- Generate predictions for new customers

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Building binary classification models using logistic regression
- Interpreting regression coefficients and odds ratios
- Evaluating classification performance using confusion matrices and ROC analysis
- Addressing class imbalance through oversampling
- Selecting models based on business objectives
- Predicting probabilities for new observations

---

## 📄 License

This repository is intended for educational and portfolio purposes only.

---

## 👤 Author

**Raahim Muzaffar Ishtiaq**

- GitHub: https://github.com/raahim27-hash


---

## ⭐ Acknowledgements

This project was completed as part of the **DTSC 560 – Data Science for Business** course and demonstrates the application of logistic regression techniques for real-world business analytics and predictive modeling using **R**.