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

**Historical glucose measurements
