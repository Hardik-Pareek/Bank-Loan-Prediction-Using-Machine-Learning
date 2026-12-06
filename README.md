# Bank Loan Prediction Using Machine Learning

## Project Overview

This project applies machine learning to bank loan data to predict loan amounts and loan approval status.

Four models are implemented in Python, covering both regression and classification techniques. The work moves from a single-variable baseline to a multi-variable model and finally to a classifier, so the effect of each modelling decision is visible directly in the results.

## Project Objectives

- Understand and implement core machine learning algorithms.
- Predict loan amounts using applicant income and financial information.
- Study the relationship between multiple financial variables.
- Apply dummy variable encoding to categorical data.
- Predict loan approval status using logistic regression.
- Evaluate and interpret model performance.

## Dataset Information

| Attribute | Detail |
|---|---|
| File | `loan_approval_dataset.csv` |
| Records | 4,269 |
| Columns | 13 — 11 applicant and financial features, a loan identifier, and the target |
| Target | `loan_status` (Approved / Rejected) |
| Class balance | 2,656 approved, 1,613 rejected |
| Source | [Kaggle — Loan Approval Prediction Dataset](https://www.kaggle.com/datasets/architsharma01/loan-approval-prediction-dataset) |

The dataset contains information about:

- **Applicant details** — number of dependents, education and self-employment status.
- **Financial details** — annual income, loan amount and loan term.
- **Credit information** — CIBIL score.
- **Asset information** — residential, commercial, luxury and bank asset values.
- **Target variable** — loan status (Approved or Rejected).

The dataset was sourced from Kaggle. Please refer to the original dataset page for its licensing and usage terms.

## Machine Learning Models Implemented

| No. | Algorithm | Objective |
|---|---|---|
| 1 | Simple Linear Regression | Predict loan amount using annual income |
| 2 | Multiple Linear Regression | Predict loan amount using income, CIBIL score and loan term |
| 3 | Multiple Linear Regression with Dummy Variables | Predict loan amount using numerical and categorical variables |
| 4 | Logistic Regression | Predict loan approval status |

## Model Evaluation Metrics

**For regression models:**
- R-squared (R²)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

**For the classification model:**
- Accuracy score
- Confusion matrix
- Precision
- Recall
- F1-score

## Results

The figures below are the outputs recorded in the notebooks. The data was split 80/20 into 3,415 training rows and 854 test rows.

### Regression — predicting loan amount

| Model | R² | RMSE |
|---|---|---|
| Simple linear regression (annual income) | 0.8517 | 3,448,385 |
| Multiple linear regression (income, CIBIL score, loan term) | 0.8517 | 3,448,101 |
| Multiple linear regression with dummy variables | 0.8517 | 3,448,101 |

Annual income correlates with loan amount at 0.927, with a regression coefficient of 2.99 — each additional unit of income is associated with roughly three units of loan amount.

Adding CIBIL score and loan term moved R² from 0.851701 to 0.851725, a change in the fifth decimal place. Adding dummy variables for education and self-employment produced the same result again. Neither step improved the model in any practical sense, which indicates that loan amount in this dataset is almost entirely explained by income.

### Classification — predicting loan approval

| Metric | Value |
|---|---|
| Accuracy | 79.86% |
| Test samples | 854 |

| Class | Precision | Recall | F1-score | Support |
|---|---|---|---|---|
| Rejected | 0.80 | 0.61 | 0.69 | 318 |
| Approved | 0.80 | 0.91 | 0.85 | 536 |

Confusion matrix:

|  | Predicted Rejected | Predicted Approved |
|---|---|---|
| **Actual Rejected** | 194 | 124 |
| **Actual Approved** | 48 | 488 |

The model identifies 91% of approvals but only 61% of rejections, missing 124 of the 318 rejected applications. Because the test set contains substantially more approvals (536) than rejections (318), overall accuracy overstates how well the model handles the outcome that matters most in credit risk — a rejected applicant.

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

Dependencies are listed in `requirements.txt`.

## Repository Structure

```text
Bank-Loan-Prediction-Using-Machine-Learning/
│
├── Dataset/
│   └── loan_approval_dataset.csv
│
├── 01_Simple_Linear_Regression.ipynb
├── 02_Multiple_Linear_Regression.ipynb
├── 03_Multiple_Linear_Regression_Dummy_Variables.ipynb
├── 04_Logistic_Regression_Loan_Approval_Prediction.ipynb
│
├── requirements.txt
├── LICENSE
└── README.md
```

## Key Learning Outcomes

- Data loading, inspection and cleaning.
- Selection of independent and dependent variables.
- Splitting data into training and test sets.
- Training and evaluating regression and classification models.
- Categorical data encoding using dummy variables.
- Interpretation of R², RMSE, confusion matrix, precision and recall.
- Data visualisation and result analysis.

## Author

**Hardik Pareek**

MBA in Finance & Data Science and AI

This project is part of my academic and practical learning journey in Machine Learning, Data Analysis and Financial Applications.

---

*Disclaimer: This project is developed for educational purposes and is not intended for actual loan approval or lending decisions.*

---

## License

The source code in this repository is released under the [MIT License](LICENSE).

The dataset (`Dataset/loan_approval_dataset.csv`) comes from [Kaggle](https://www.kaggle.com/datasets/architsharma01/loan-approval-prediction-dataset) and is **not** covered by this license. Refer to the original dataset page for its terms.
