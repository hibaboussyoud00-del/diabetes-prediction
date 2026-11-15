# Diabetes Progression Prediction

## Project Overview
This project applies **Supervised Machine Learning (Regression)** using Scikit-Learn to predict the quantitative measure of disease progression one year after baseline, based on patient health indicators.

## Dataset
- **Source:** Scikit-Learn built-in Diabetes Dataset (`load_diabetes`).
- **Dimensions:** 442 patients, 10 baseline features (such as `age`, `sex`, `bmi`, `bp`, and serum measurements `s1`–`s6`).

##  Workflow & Methodology
1. **Data Exploration:** Loaded the dataset using Pandas, checked shapes, and inspected statistical distributions.
2. **Data Splitting:** Divided the data into training and validation sets using `train_test_split`.
3. **Baseline Model:** Established a baseline predictor using the training mean, resulting in an MAE of **61.63**.
4. **Decision Tree Regressor:** Trained a standard decision tree (`MAE: 62.84`).
5. **Model Complexity Tuning:** Evaluated various hyperparameter values for `max_leaf_nodes` ([5, 10, 25, 50, 100]) to balance underfitting and overfitting. The optimal single tree was achieved at **10 leaf nodes** (`MAE: 51.18`).
6. **Random Forest Regressor:** Implemented an ensemble method combining multiple decision trees, achieving the best performance (`MAE: 48.05`).
7. **Feature Importance:** Analyzed which features drove predictions the most, identifying **BMI** (`bmi`) as the most dominant predictor (approx. 38.4%), followed by `s5` and blood pressure (`bp`).

##  Results (Mean Absolute Error - MAE)
- **Baseline Model:** `61.63`
- **Best Decision Tree (10 leaves):** `51.18`
- **Random Forest:** `48.05` *(Best Performing Model)*

##  What I Learned
- Understanding the trade-off between model complexity and generalization (avoiding overfitting/underfitting by tuning `max_leaf_nodes`).
- The power of ensemble methods (Random Forest) in averaging out individual tree errors to improve prediction accuracy.

##  Limitations
This is an educational project designed for learning machine learning fundamentals and is **not** a validated medical diagnostic tool.
