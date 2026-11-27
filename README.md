# Blood Glucose Prediction in Type 1 Diabetes Using Machine Learning

## Overview

This project focuses on predicting future blood glucose levels in individuals with Type 1 Diabetes (T1D) using machine learning techniques and historical health measurements from the **BrisT1D dataset**.

The primary objective is to predict blood glucose levels one hour ahead using recent glucose measurements, insulin, carbohydrate intake and smartwatch-derived activity data.

The project investigates the impact of different validation strategies, compares multiple regression algorithms, performs feature ablation and explores multi-horizon glucose forecasting.

## Research Objectives

- Predict blood glucose levels 60 minutes ahead.
- Compare the performance of different machine learning regression algorithms.
- Investigate the impact of random validation versus participant-level validation.
- Identify the contribution of historical glucose, insulin and smartwatch features.
- Evaluate forecasting performance across multiple time horizons.
- Examine how well models generalise to previously unseen individuals.

## Dataset

The project uses the **BrisT1D Blood Glucose Prediction dataset**, available through the Kaggle competition.

Dataset characteristics:

| Property | Description |
|---|---|
| Training samples | 177,024 |
| Training columns | 508 |
| Test samples | 3,644 |
| Test columns | 507 |
| Participants | 9 |
| Prediction target | Blood glucose after 60 minutes |
| Measurement unit | mmol/L |

The dataset includes historical glucose measurements, insulin and carbohydrate information, and smartwatch-related measurements.

## Features Used

A total of 11 input features were selected.

**Historical glucose measurements**
- bg-0:05
- bg-0:10
- bg-0:15
- bg-0:20
- bg-0:25
- bg-0:30

**Additional measurements**
- insulin-0:05
- carbs-0:05
- hr-0:05
- steps-0:05
- cals-0:05

**Target variable:** `bg+1:00`

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Joblib
- Jupyter Notebook

## Project Workflow

1. Dataset loading and exploration.
2. Exploratory data analysis and visualisation.
3. Feature selection.
4. Missing-value handling using median imputation.
5. Model training and evaluation.
6. Random hold-out validation.
7. Multi-horizon forecasting.
8. Participant-level cross-validation.
9. Feature ablation experiments.
10. Model saving and prediction.

## Machine Learning Models

Four regression approaches were implemented:

**1. Linear Regression**

Used as a baseline regression model to capture linear relationships between input features and future glucose levels.

**2. Random Forest Regressor**

An ensemble of decision trees used to capture nonlinear relationships and interactions between features.

**3. XGBoost Regressor**

A gradient-boosting algorithm that builds decision trees sequentially to improve prediction performance.

**4. Voting Ensemble**

Combines Linear Regression, Random Forest and XGBoost predictions using equal-weight averaging.

## Validation Strategies

Three validation approaches were investigated:

- **Random Hold-out (80:20):** Randomly divides observations into training and validation sets.
- **Five-Fold Cross-Validation:** Evaluates model performance using five shuffled folds.
- **Leave-One-Person-Out (LOPO):** Uses nine participant-level folds, keeping one participant entirely outside the training data in each fold.

LOPO validation is particularly important because it evaluates whether a model can generalise to individuals who were not included during training.

## Experimental Results

### Random 80:20 Hold-out Validation

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Random Forest | 1.5114 | **2.0671** | 0.5276 |
| Voting Ensemble | 1.5628 | 2.1061 | 0.5096 |
| XGBoost | 1.6210 | 2.1698 | 0.4795 |
| Linear Regression | 1.6738 | 2.2440 | 0.4433 |

Random Forest achieved the lowest RMSE under random hold-out validation.

### Participant-Level Validation

| Model | Mean LOPO RMSE |
|---|---:|
| Linear Regression | 2.354 |
| Random Forest | 2.419 |
| XGBoost | 2.353 |
| Voting Ensemble | **2.310** |

An important observation was the reversal in model rankings.

Random Forest performed best under random validation, whereas the Voting Ensemble achieved the lowest mean error under LOPO validation.

Random Forest's RMSE increased by approximately 18.1% compared with shuffled five-fold validation.

### Feature Ablation Study

The ablation study investigated the contribution of different feature groups.

| Experiment | Mean LOPO RMSE |
|---|---:|
| All 11 features | 2.419 |
| Without glucose history | 3.431 |
| Glucose history only | 2.452 |
| Without insulin | 2.401 |
| Without smartwatch features | 2.445 |

Historical glucose measurements provided the strongest predictive information in the selected feature configuration.

Removing glucose history increased RMSE by approximately 41.8%.

### Multi-Horizon Forecasting

A multi-output Random Forest model was used to predict glucose at four different forecasting horizons.

| Forecast Horizon | MAE | RMSE |
|---|---:|---:|
| 15 minutes | 1.301 | 1.714 |
| 30 minutes | 1.820 | 2.344 |
| 45 minutes | 2.213 | 2.815 |
| 60 minutes | 2.512 | 3.158 |

The results demonstrate increasing prediction error as the forecasting horizon increases.

*Note: The multi-horizon experiment uses a separate sequence-filtered dataset and evaluation split, so its results should not be directly compared with the main validation results.*

## Evaluation Metrics

The following metrics were used:

- **Mean Absolute Error (MAE):** Measures average absolute prediction error.
- **Root Mean Squared Error (RMSE):** Penalises larger prediction errors more heavily.
- **R² Score:** Measures the proportion of target variance explained by the model.

RMSE was considered the primary evaluation metric.

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/brist1d-glucose-prediction.git
```

### 2. Navigate to the project directory

```bash
cd brist1d-glucose-prediction
```

### 3. Install dependencies

```bash
pip install numpy pandas matplotlib scikit-learn xgboost joblib jupyter
```

### 4. Download the dataset

Download the BrisT1D dataset from the Kaggle competition:

https://www.kaggle.com/competitions/brist1d

Place `train.csv` and `test.csv` in the appropriate dataset directory.

### 5. Run the notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells sequentially.

Update the dataset file paths in the notebook according to your local directory structure.

## Limitations

- The dataset contains only nine participants.
- The number of selected participants limits population-level generalisation.
- Only 11 features were used in the primary forecasting experiments.
- Hyperparameter optimisation was not performed.
- The ensemble uses equal prediction weights.
- A persistence baseline was not included.
- Statistical hypothesis testing was not conducted.
- Clinical validation and clinical error-grid analysis were not performed.

## Future Improvements

- Evaluate the models using larger and more diverse datasets.
- Introduce additional temporal and glucose trend features.
- Incorporate insulin-on-board and carbohydrate history.
- Explore personalised glucose prediction models.
- Investigate LSTM, GRU and Transformer-based architectures.
- Optimise ensemble weights using group-aware validation.
- Include persistence and classical time-series baselines.
- Evaluate clinical relevance using glucose error-grid analysis.
- Investigate prediction uncertainty and safety-oriented alerts.

## Disclaimer

This project is intended for academic and research purposes only. It is not a clinically validated medical device and must not be used for diagnosis, insulin dosing or independent medical decision-making.

## Acknowledgements

The project uses the publicly available BrisT1D Blood Glucose Prediction dataset.

Dataset: https://www.kaggle.com/competitions/brist1d

---

**Project Focus:** Machine Learning | Type 1 Diabetes | Blood Glucose Forecasting | Ensemble Learning | Feature Ablation | Cross-Validation | Healthcare AI
