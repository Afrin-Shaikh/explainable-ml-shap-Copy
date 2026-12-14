# Explainable Machine Learning with SHAP

## About the Project

This project explores how machine learning models make predictions and how we can understand the factors influencing those predictions.

As part of my Responsible AI coursework at Krea University, I trained and compared different classification models and used SHAP (SHapley Additive exPlanations) to interpret their predictions.

## Objectives

- Build and compare classification models.
- Evaluate model performance using accuracy and ROC-AUC.
- Understand which features influence model predictions.
- Use explainable AI techniques to make model decisions easier to interpret.

## Models Used

- Logistic Regression
- Decision Tree

## Methodology

1. Prepared the dataset for model training.
2. Split the data into training and testing sets using a stratified 70:30 split.
3. Trained Logistic Regression and Decision Tree classifiers.
4. Compared their performance using evaluation metrics.
5. Applied SHAP to understand feature contributions and model predictions.

## Results

| Model | Accuracy | ROC-AUC |
|---|---:|---:|
| Logistic Regression | 75.7% | 0.753 |
| Decision Tree | 67.5% | 0.604 |

Logistic Regression performed better than the Decision Tree model on both evaluation metrics.

## Explainability with SHAP

I explored different SHAP visualisations:

- **SHAP Bar Plot:** Shows overall feature importance.
- **SHAP Beeswarm Plot:** Shows how features influence predictions across observations.
- **SHAP Dependence Plot:** Helps understand the relationship between individual features and model output.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- SHAP
- Matplotlib

## What I Learned

Through this project, I learned that good model performance is not the only important part of machine learning. Understanding why a model makes a particular prediction is equally important. I also gained practical experience comparing models and interpreting their predictions using SHAP.


