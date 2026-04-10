# Ransomware Classification with Boosting Models

## Overview
This repository contains a machine learning project dedicated to classifying and detecting ransomware using advanced tree-based and boosting algorithms. The project utilizes various implementations of ensemble methods to find the most accurate model for identifying ransomware based on extracted system and file features.

## Models Evaluated
- **Decision Trees** (Baseline & Feature Importance)
- **Random Forest** (Feature Selection via RFE)
- **Gradient Boosting Classifier**
- **AdaBoost Classifier** 
- **XGBoost Classifier**
- **LightGBM Classifier**

Hyperparameter tuning is performed using both `GridSearchCV` and `RandomizedSearchCV` to optimize the evaluation metrics for each model.

## Dataset
The dataset utilized comprises extracted features characterizing software behavior and structure. The original data resides in the `data/` directory:
- `combined_without_3gram.csv`
- `Selected.csv` 

*(Note: Data files might not be included in the remote repository depending on their size. Please ensure you place the appropriate CSV files in the `data/` folder before running the notebook).*

## Project Structure
- `ransomware-boosting-classification.ipynb`: The main structured Jupyter Notebook that contains all phases of the data science lifecycle:
  1. Imports and Setup
  2. Data Loading
  3. Exploratory Data Analysis (EDA)
  4. Feature and Target Separation
  5. Feature Importance and Selection
  6. Data Preprocessing (Scaling and removing correlated features)
  7. Model Training and Evaluation
  8. Hyperparameter Tuning

## Installation & Requirements

Ensure you have Python 3.8+ installed. You can install all corresponding dependencies using the provided `requirements.txt`:

```bash
pip install -r requirements.txt
```

### Dependencies
The main libraries used are:
- `pandas` and `numpy` for data manipulation
- `matplotlib` and `seaborn` for visualization
- `scikit-learn` for preprocessing, baseline modeling, and evaluation
- `imbalanced-learn` for handling class imbalances (`SMOTE`)
- `xgboost` and `lightgbm` for boosting architectures
- `feature-engine` for removing highly correlated features

## Usage
1. Clone this repository.
2. Install the necessary dependencies specified above.
3. Place your data files in the `data/` directory.
4. Launch `jupyter notebook` in your terminal and open `ransomware-boosting-classification.ipynb`.
5. Run the cells sequentially to observe data processing, modeling, and detailed evaluation metrics (Accuracy, Precision, Recall, and Confusion Matrices).
