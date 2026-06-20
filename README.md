# Traffic Volume Prediction

A machine learning project to predict hourly traffic volume on an interstate corridor using weather and time features.

## Overview

This project demonstrates a basic ML workflow:
- **Data Exploration & Cleaning:** Analyze dataset, handle missing values and duplicates
- **Feature Engineering:** Extract hour and weekend indicator from timestamps  
- **Data Normalization:** Scale features using StandardScaler
- **Model Training:** Train a regression model to predict traffic volume
- **Evaluation:** Measure performance using R², RMSE, and MAE

## Dataset

**Metro Interstate Traffic Volume** (48K hourly records)

Features:
- `temp` - Temperature (Kelvin)
- `rain_1h`, `snow_1h` - Precipitation 
- `clouds_all` - Cloud cover %
- `weather_main` - Weather condition
- `date_time` - Timestamp
- `traffic_volume` - Target variable (cars/hour)

## What We Did

1. **Explored** - Checked shape, missing values, duplicates, basic stats
2. **Cleaned** - Removed duplicates and invalid temperature readings
3. **Engineered** - Created `hour` and `is_weekend` features from timestamps
4. **Normalized** - Applied StandardScaler to features (fit on training data only)
5. **Trained** - Built Random Forest regression model
6. **Evaluated** - Measured accuracy with R², RMSE, MAE metrics

## Key Results

- **R² Score:** 0.783 (model explains ~78% of traffic variance)
- **RMSE:** 926.7 cars/hour
- **MAE:** 561.3 cars/hour
- **Top Feature:** Hour of day is the strongest predictor

## Tech Stack

- Python 3.8+
- Jupyter Notebook
- Pandas, NumPy, Scikit-Learn, Matplotlib

## How to Run

```bash
# Install dependencies
pip install pandas numpy scikit-learn matplotlib

# Open notebook
jupyter notebook traffic_volume_prediction.ipynb
```

Run cells sequentially. The notebook includes data exploration, preprocessing, model training, and evaluation with visualizations.

## Key Learnings

✓ Hour of day strongly influences traffic volume  
✓ Data cleaning and feature engineering are critical  
✓ Train/test split prevents overfitting  
✓ Multiple evaluation metrics provide complete picture  
✓ Normalization helps model convergence
