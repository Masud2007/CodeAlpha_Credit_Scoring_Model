# Credit Scoring Model – CodeAlpha Internship

## 1. Project Overview

This project focuses on predicting customer creditworthiness using Machine Learning classification algorithms.

The model classifies customers into two categories:
- **Good Credit (Class 1)**
- **Bad Credit (Class 2)**

This project was developed as part of the CodeAlpha Machine Learning Internship.

## 2. Dataset

- **Dataset:** German Credit Risk Dataset
- **Source:** UCI Machine Learning Repository
- **Total Records:** 1,000
- **Original Input Features:** 20
- **Target Variable:** `class`

The dataset contains customer financial and personal information used to predict credit risk.

## 3. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 4. Machine Learning Algorithms

Two classification algorithms were implemented:

1. **Logistic Regression**
2. **Random Forest Classifier**

## 5. Data Preprocessing

The following preprocessing steps were performed:

- Loaded the German Credit Risk dataset.
- Separated input features and target variable.
- Converted categorical features into numerical values using One-Hot Encoding.
- Generated 48 encoded features.
- Split the dataset into 80% training data and 20% testing data.
- Applied Standard Scaling for Logistic Regression.

## 6. Model Evaluation

Both models were evaluated using accuracy, precision, recall, F1-score and ROC-AUC.

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 78.5% | 77.0% |
| Bad Credit Precision | 0.66 | 0.72 |
| Bad Credit Recall | 0.58 | 0.38 |
| Bad Credit F1-score | 0.62 | 0.50 |
| ROC-AUC | 0.800 | 0.797 |

## 7. Confusion Matrix

### Logistic Regression

```text
[[122  18]
 [ 25  35]]
```

### Random Forest

```text
[[131   9]
 [ 37  23]]
```

Class order: Good Credit (1), Bad Credit (2).

## 8. ROC Curve Analysis

The ROC curve was generated to compare the classification performance of both models.

- Logistic Regression ROC-AUC: 0.800
- Random Forest ROC-AUC: 0.797

Logistic Regression achieved a slightly higher ROC-AUC score.

## 9. Feature Importance

Random Forest feature importance analysis identified influential features, including:

- Attribute5 – Credit amount
- Attribute13 – Age
- Attribute2 – Credit duration
- Attribute1_A14 – Encoded checking account category
- Attribute8 – Installment rate

## 10. Conclusion

Both Logistic Regression and Random Forest were successfully implemented for credit risk classification
