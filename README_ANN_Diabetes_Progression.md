# Artificial Neural Network for Predicting Diabetes Disease Progression

A Computational Intelligence coursework project that uses an **Artificial Neural Network (ANN)** to estimate a continuous diabetes disease-progression measure from baseline patient-related measurements.

## Overview

This project uses Scikit-learn's `MLPRegressor`, a multilayer perceptron neural network, to perform a **regression** task. It predicts a quantitative measure of diabetes disease progression one year after baseline.

The project uses the public Diabetes dataset included in Scikit-learn. It contains **442 samples** and **10 input features**.

### Input Features

- Age
- Sex
- Body mass index (BMI)
- Average blood pressure (BP)
- Six blood-serum measurements (`s1`–`s6`)

**Target:** A continuous quantitative measure of disease progression one year after baseline.

## Model Design

The workflow is:

1. Load the Diabetes dataset from Scikit-learn.
2. Split the data into training and testing sets (80% / 20%) using `random_state=42`.
3. Standardize the input features. The scaler is fitted on the training data only, then applied to the test data to avoid data leakage.
4. Train an `MLPRegressor` with two hidden layers containing 64 and 32 neurons.
5. Generate predictions for the test set.
6. Evaluate the model and compare it with a simple mean-prediction baseline.
7. Plot actual values against predicted values.

### Neural Network Configuration

| Setting | Value |
|---|---|
| Model | `MLPRegressor` |
| Hidden layers | `(64, 32)` |
| Activation | ReLU |
| Solver / optimizer | Adam |
| L2 regularization (`alpha`) | 0.001 |
| Initial learning rate | 0.001 |
| Maximum iterations | 3000 |
| Early stopping | Enabled |
| Validation fraction | 0.15 |
| Random state | 42 |

## Results

On the reported 80/20 split, the model was evaluated on 89 test samples:

| Metric | MLPRegressor | Mean baseline |
|---|---:|---:|
| MAE | 46.18 | 64.01 |
| RMSE | 56.21 | 73.22 |
| R² | 0.404 | -0.012 |

The MLPRegressor performed better than the mean-prediction baseline on this particular split: it achieved lower MAE and RMSE and a higher R² score. The R² result indicates that the model explains part of the variation in the test targets, but prediction errors remain considerable.

The notebook also creates an actual-versus-predicted scatter plot, with a diagonal reference line to help visualize prediction accuracy.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Scikit-learn

## Repository Contents

- `ANN_MLPRegressor_Project.ipynb` — Notebook for loading the dataset, preprocessing, training, evaluation, baseline comparison, and visualization.
- `ANN_MLPRegressor_Project_Report.pdf` — Project report describing the model, methodology, results, and conclusions.
- `ANN_actual_vs_predicted.png` — Optional output image generated when the notebook is run (include it in the repository if you want to display the result).

## Run the Notebook

1. Install Python and Jupyter Notebook, or open the notebook in Google Colab.
2. Install the required packages:

   ```bash
   pip install numpy matplotlib scikit-learn
   ```

3. Open `ANN_MLPRegressor_Project.ipynb`.
4. Run the cells in order.

## Limitations and Responsible Use

This is an educational machine-learning experiment, **not a clinical diagnostic tool**. It must not be used to diagnose diabetes, estimate an individual's medical outcome, or make treatment decisions. The reported performance is based on one train/test split and should not be interpreted as clinical validation.

Possible future work includes comparing alternative neural-network architectures, tuning hyperparameters with cross-validation, and evaluating other regression models such as linear regression and random forests.

## Academic Context

**Course:** AI312 – Computational Intelligence  
**Project:** Artificial Neural Network for Predicting Diabetes Disease Progression
