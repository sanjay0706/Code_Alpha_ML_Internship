# Credit Scoring Model

## Project Overview
This project is developed for the CodeAlpha Artificial Intelligence Internship task.

The Credit Scoring Model predicts whether a customer is creditworthy or not based on financial details such as income, age, loan amount, credit history, employment years, and existing debt.

## Objective
To build a machine learning classification model that predicts credit risk as Good or Bad.

## Dataset
The dataset contains the following features:

- income
- age
- loan_amount
- credit_history
- employment_years
- debt
- credit_risk

## Target Column
credit_risk

Values:
- Good
- Bad

## Algorithm Used
Random Forest Classifier

## Project Workflow
1. Load dataset
2. Clean missing values
3. Encode target column
4. Split data into training and testing sets
5. Apply feature scaling
6. Train Random Forest model
7. Evaluate using performance metrics
8. Save output graphs

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

## Folder Structure

```text
credit-scoring-model/
│
├── data/
│   └── credit_scoring_dataset.csv
│
├── src/
│   └── model.py
│
├── outputs/
│   ├── confusion_matrix.png
│   ├── model_metrics_graph.png
│   └── feature_importance.png
│
├── README.md
├── requirements.txt