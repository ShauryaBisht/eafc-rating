# EA FC Player Rating Predictor (`eafc-rating`)

A machine learning pipeline that predicts EA Sports FC overall player ratings from core in-game player statistics using Python, Pandas, NumPy, and Scikit-learn.

## Overview

This project explores how well ensemble and tree-based regression models can estimate a player's overall rating (`OVA` / overall score) across **14,000+ player records** using raw in-game attribute distributions. It covers data preprocessing, exploratory analysis, model comparison, and hyperparameter tuning with `GridSearchCV`.

## Results

| Metric | Value |
| :--- | :--- |
| **Dataset Size** | 14,000+ player records |
| **Best Model** | Random Forest Regressor (tuned) |
| **$R^2$ Score** | **96.5%** (up from 94.4% in earlier iterations) |
| **Mean Absolute Error (MAE)** | **0.96** (improved from 1.16 in earlier iterations) |

## Models Evaluated

* Decision Tree Regressor
* Random Forest Regressor
* AdaBoost
* Voting Classifier / Ensemble experiments
* Hyperparameter tuning via `GridSearchCV`

## Tech Stack

* **Language:** Python
* **Data Processing:** Pandas, NumPy
* **Machine Learning:** Scikit-learn
* **Visualization / Analysis:** Seaborn, Jupyter Notebook

## Getting Started

1. **Clone the repository**
   ```bash
   git clone [https://github.com/ShauryaBisht/eafc-rating.git](https://github.com/ShauryaBisht/eafc-rating.git)
   cd eafc-rating
