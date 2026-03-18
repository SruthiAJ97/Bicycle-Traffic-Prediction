# Bicycle Traffic Prediction

## Overview
Built a machine learning model to predict daily bicycle traffic using historical and weather data. The project focuses on time-series feature engineering and improving prediction accuracy beyond a linear baseline.

## Approach
- Preprocessing: datetime conversion, missing value imputation, outlier removal  
- Feature Engineering:
  - Temporal features (month, day, weekday, weekend)
  - Cyclical encoding (seasonality using sin/cos)
- Models:
  - Baseline → Linear Regression
  - Final → Random Forest Regressor
- Validation: TimeSeriesSplit (preserves time order)
- Metric: Mean Absolute Error (MAE)

## Results
- Random Forest outperformed the baseline
- Captured seasonal trends, weather impact, and weekly patterns

## Tech Stack
Python (Pandas, NumPy, Scikit-learn, Matplotlib)

## Key Takeaways
- Feature engineering is critical for time-series problems  
- Tree-based models outperform linear models for non-linear patterns  
- TimeSeriesSplit avoids data leakage  
