# Orlando Housing Market Analysis & Forecasting

## Overview
This project analyzes housing market trends in the Orlando, Florida metro area and builds machine learning models to forecast **price per square foot (PPSF)** at the city level.

## Objectives
- Analyze historical housing trends across cities
- Build predictive models for PPSF
- Evaluate model performance using 2025 holdout data
- Forecast 2026 housing prices
- Visualize geographic price trends using heatmaps

## Data
- Source: Redfin Market Tracker dataset
- Aggregation: City-level, yearly

## Methods
- Feature engineering (lag variables)
- Models:
  - Random Forest
  - XGBoost
  - LightGBM
- Evaluation metrics:
  - RMSE
  - MAE
  - R²

## Results
- Best model: XGBoost (based on the lowest RMSE)
- Model evaluated on actual 2025 data
- Forecasted PPSF for 2026 using recursive time-series prediction

## Visualizations
- Market trends over time
- Model comparison
- Actual vs predicted prices (2025)
- Forecasted growth (2026)
- Geographic heatmap of predicted price changes

## Key Insights
- Recent PPSF trends strongly predict future prices
- Certain cities show significantly higher growth potential
- Geographic clusters of price appreciation exist within the metro area

## How to Run
```bash
pip install -r requirements.txt