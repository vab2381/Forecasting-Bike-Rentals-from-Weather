# Weather-Driven Bike Rental Demand

[Русская версия](README_RU.md) · [Russian notebook](bike_rental_demand_weather_RU.ipynb) · [English notebook](bike_rental_demand_weather_EN.ipynb)

## Business objective

The project forecasts hourly bike rentals for fleet availability planning. It compares linear regression, decision trees, and nearest neighbors using time-of-day, seasonal, weather, and operating-status features. **RMSE** guides tuning and gives greater weight to large forecast errors.

## Forecasting task

The regression target is hourly rental demand. RMSE guides model comparison and tuning, while MAE expresses the mean absolute error in rentals per hour.

## Data and evaluation design

Each observation represents one hour, and the target is rental count. Features cover temperature, humidity, wind and other weather, time of day, season, and service operation. Demand is right-skewed, with some structural zeros on non-operating days. The EDA checks those observations separately because zero demand during closure has a different meaning from demand during an operating hour.

## Experiments

1. **Linear reference.** Evaluate linear regression to establish an RMSE benchmark.
2. **Nonlinear candidates.** Compare kNN and a decision tree. Numeric features are scaled for kNN because distance depends on feature scale. The decision tree uses its own preprocessing without that requirement.
3. **Tuning and diagnostics.** Use Optuna to select hyperparameters, compare variants on common folds, and assess the chosen model on test. Permutation importance complements the analysis of weather and calendar features.

## Results

Tuned **kNN** had the lowest RMSE in the recorded five-fold comparison. On held-out data, its MAE was **241.44 rentals per hour** and its RMSE was **372.90**.

| Model and split | RMSE | MAE | R² |
| --- | ---: | ---: | ---: |
| Linear regression, cross-validation | 413.90 | 310.09 | 0.589 |
| Tuned kNN, cross-validation | **310.69** | **212.93** | **0.767** |
| Tuned kNN, held-out test | 372.90 | 241.44 | 0.660 |

Cross-validation rows compare models under the same procedure. The test row shows that the selected model's metrics are sensitive to the evaluation data.

The linked notebooks show saved results from the original run, including selected aggregate outputs.

![Importance of weather and time features on the test set](results.png)

## Interpretation

Overall test error is a starting point for planning. Resource allocation is particularly sensitive to peak hours, so further evaluation should examine seasons, operating hours, and the high-demand tail separately. Input data and the trained model are excluded.

**Tools.** pandas, scikit-learn, Optuna, PhiK, and seaborn.

## Project materials

- [English notebook](bike_rental_demand_weather_EN.ipynb)
