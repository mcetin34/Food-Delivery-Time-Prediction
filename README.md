# Food Delivery Time Prediction

## Project Overview

This project predicts food delivery times using machine learning to support logistics planning, operational efficiency and customer communication.

## Dataset

- Training records: 45,593
- External test records: 11,399
- Target variable: Delivery time in minutes

## Methodology

- Exploratory Data Analysis (EDA)
- Data Cleaning
- Missing Value Imputation
- Coordinate Correction
- Haversine Distance Calculation
- Feature Engineering
- Ordinal Encoding
- Regression Model Comparison

## Machine Learning Models

- Linear Regression
- Ridge
- Lasso
- ElasticNet
- K-Nearest Neighbors
- Decision Tree
- Extra Tree
- XGBoost
- Gradient Boosting

## Model Performance

Gradient Boosting Regressor achieved the best observed performance.

| Metric | Reference Features | Expanded Features |
|---|---:|---:|
| R² | 0.3729 | 0.6315 |
| RMSE | 7.42 min | 5.68 min |
| MAE | 5.80 min | 4.50 min |

The expanded feature set reduced the mean absolute error by approximately 22.4%.

Both feature sets were evaluated using Gradient Boosting. These results are not the published results of the original LSTM model.

## Traffic Scenario Analysis

| Traffic Density | Predicted Delivery Time |
|---|---:|
| Low | 22.7 min |
| Medium | 26.3 min |
| High | 27.7 min |
| Jam | 29.2 min |

## Streamlit Application

The trained model has been integrated into a centralized Applied AI & Data Science Studio application.

Users can estimate delivery times by adjusting courier age, courier rating, distance, vehicle condition, multiple deliveries and traffic density.

## Business Applications

- Logistics and delivery planning
- Estimated delivery time prediction
- E-commerce operations
- Customer experience improvement
- Operational decision support

## Technologies

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, Joblib and Streamlit.

## Environment

- Python 3.13
- Scikit-learn 1.6.1
- XGBoost 3.4.1

## Limitations

Haversine distance represents straight-line distance rather than actual road distance. Coordinate corrections are based on observed data patterns.

Missing values were imputed before the internal data split, and the holdout was used for model selection. Independent validation is required before production deployment.

## References

- [Original Project](https://amanxai.com/2023/01/02/food-delivery-time-prediction-using-python/)
- [Kaggle Dataset](https://www.kaggle.com/datasets/gauravmalik26/food-delivery-dataset)

## Author

Murat Çetin
