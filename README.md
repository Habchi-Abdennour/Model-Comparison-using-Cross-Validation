# Model Comparison using Cross-Validation (CV)

## 📌 Objective

The purpose of this project is to understand and practice
Cross-Validation (CV) using `cross_val_score` in scikit-learn.

We compare three different machine learning models on the Breast Cancer
dataset:

-   Logistic Regression
-   Random Forest
-   Support Vector Machine (SVM)

The goal is to properly evaluate models using 5-fold cross-validation.

------------------------------------------------------------------------

## 📊 What is Cross-Validation?

Cross-validation is a resampling technique used to evaluate machine
learning models on limited data.

In 5-fold CV: - The dataset is split into 5 equal parts. - The model
trains on 4 folds and tests on 1 fold. - This process repeats 5 times. -
We compute: - Mean accuracy - Standard deviation (model stability)

This reduces overfitting and provides a more reliable performance
estimate.

------------------------------------------------------------------------

## 📈 Results

### Logistic Regression

scores : \[0.98245614 0.98245614 0.97368421 0.97368421 0.99115044\]\
mean 0.9806862288464524\
std 0.006539441283506109

### Random Forest

scores : \[0.93859649 0.93859649 0.98245614 0.96491228 0.96460177\]\
mean 0.9578326346840551\
std 0.016984216442956078

### SVM

scores : \[0.97368421 0.95614035 1. 0.96491228 0.97345133\]\
mean 0.9736376339077782\
std 0.014678541667933545

------------------------------------------------------------------------

## 📊 Performance Summary

  Model                 Mean Accuracy   Std Dev
  --------------------- --------------- ---------
  Logistic Regression   0.9807          0.0065
  SVM                   0.9736          0.0147
  Random Forest         0.9578          0.0170

------------------------------------------------------------------------

## 🧠 Key Learning Points

-   Cross-validation is more reliable than a single train/test split.
-   Standard deviation measures model stability.
-   Scaling is required for Logistic Regression and SVM.
-   Tree-based models (Random Forest) do not require scaling.
-   Logistic Regression achieved the best performance on this dataset.

------------------------------------------------------------------------

## 🎯 Conclusion

This project was created to understand: - How `cross_val_score` works -
Why cross-validation is important - How to compare multiple models
correctly - The impact of feature scaling

Cross-validation is a fundamental concept in machine learning and
essential for building robust models.
