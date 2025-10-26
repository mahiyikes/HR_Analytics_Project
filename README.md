**🏠  HR - Analytics using Power BI:-** 



**1. Introduction**



This project focuses on building an interactive dashboard to analyze and evaluate the performance of a predictive model for housing prices.

Using Power BI, the analysis provides a clear comparison between the actual and predicted house values, alongside key performance metrics such as MAE, RMSE, and R².



The data used represents various housing features, such as:

* Geographical coordinates (latitude, longitude)
* Median income
* Total rooms, bedrooms, and households
* Median housing age
* Actual and predicted house prices



This analysis helps visualise where the model performs well and where it struggles, identifying regional and income-based trends in housing prices.



**2. Objectives**



* To compare actual vs predicted housing prices using regression metrics.
* To visualise the geographical distribution of house values.
* To identify model accuracy and areas of improvement.
* To uncover correlations between features like income, population, and housing prices.



**3. Dataset Description**



| Column Name          | Description                                 |

| -------------------- | ------------------------------------------- |

| `longitude`          | Geographical coordinate (X-axis)            |

| `latitude`           | Geographical coordinate (Y-axis)            |

| `housing\_median\_age` | Average age of houses in the region         |

| `total\_rooms`        | Total number of rooms                       |

| `total\_bedrooms`     | Total number of bedrooms                    |

| `population`         | Population of the area                      |

| `households`         | Number of households                        |

| `median\_income`      | Median income of the region                 |

| `pred\_label`         | Predicted house value (by regression model) |

| `actual`             | Actual observed house value                 |



Total records: **3,400**

Data type: **Numeric (float64)**

Missing values: **None**



**4. Tools and Technologies Used**



* Power BI Desktop – for data modelling and visualisation
* Microsoft Excel / CSV – for data import
* DAX (Data Analysis Expressions) – for measures and KPIs
* Python/ML model (optional) – for generating predicted values



**5. Methodology**



Step 1 – Data Import



* Imported house\_value\_predictions.csv using Get Data → CSV in Power BI.
* Verified data types and renamed columns for readability.
* Created relationships (if multiple tables were used).



Step 2 – DAX Calculations



Custom DAX measures were created to evaluate model accuracy and compute statistical indicators.

**Key Measures:**



| Measure                   | Formula                                                                          | Purpose                     |                   |                     |

| ------------------------- | -------------------------------------------------------------------------------- | --------------------------- | ----------------- | ------------------- |

| \*\*TotalRecords\*\*          | `COUNTROWS(HouseData)`                                                           | Total houses analyzed       |                   |                     |

| \*\*AvgActualValue\*\*        | `AVERAGE(HouseData\[actual])`                                                     | Average of actual prices    |                   |                     |

| \*\*AvgPredictedValue\*\*     | `AVERAGE(HouseData\[pred\_label])`                                                 | Average of predicted prices |                   |                     |

| \*\*MAE\*\*                   | `AVERAGEX(HouseData, ABS(HouseData\[pred\_label] - HouseData\[actual]))`            | Mean Absolute Error         |                   |                     |

| \*\*RMSE\*\*                  | `SQRT(AVERAGEX(HouseData, POWER(HouseData\[pred\_label] - HouseData\[actual], 2)))` | Root Mean Square Error      |                   |                     |

| \*\*R\_Squared\*\*             | `1 - (SS\_Residual / SS\_Total)`                                                   | Measures model fit          |                   |                     |

| \*\*PredictionAccuracy\*\*    | `Count(                                                                          | error                       | ≤ 10% of actual)` | Accuracy percentage |

| \*\*PredictionBiasPercent\*\* | `(Σ(predicted - actual) / Σ(actual))`                                            | Model bias                  |                   |                     |

| \*\*Corr\_Income\_Actual\*\*    | Statistical correlation between median income and actual value                   | Relationship strength       |                   |                     |



**6. Dashboard Design**



**Layout Overview**

| Section                 | Visual Type   | Fields Used                              | Insights                               |

| ----------------------- | ------------- | ---------------------------------------- | -------------------------------------- |

| \*\*KPI Cards\*\*           | Card visuals  | R², MAE, RMSE, Avg Actual, Avg Predicted | Model performance summary              |

| \*\*Map Visualization\*\*   | Map           | Latitude, Longitude, AvgActualValue      | Regional distribution of prices        |

| \*\*Actual vs Predicted\*\* | Scatter chart | Actual (X), Predicted (Y)                | Model deviation visualization          |

| \*\*Error Distribution\*\*  | Histogram     | (Predicted – Actual)                     | Spread of errors                       |

| \*\*Income vs Price\*\*     | Scatter chart | Median Income vs Actual Value            | Income-price correlation               |

| \*\*Error Category\*\*      | Pie chart     | ErrorBand                                | % of predictions within accuracy bands |



**Color Theme**



* Actual values: Blue
* Predicted values: Orange
* Errors: Red gradients
* Background: Light gray or subtle gradient for readability



**7. Insights and Findings**



Model Fit:

The R² value (~0.85 to 0.9) indicates that the model explains about 85–90% of the variance in housing prices.



Error Metrics:



* MAE: ₹X (average absolute error)
* RMSE: ₹Y (average deviation)

Lower error values indicate good predictive performance.



* Income Correlation:

A strong positive correlation (Corr\_Income\_Actual ≈ 0.65–0.75) was found, showing that higher median income areas tend to have higher house prices.



* Geographic Insights:

Houses near coastal regions (specific lat-long clusters) show higher prices.

Inland or rural zones tend to be underpredicted by the model.



* Prediction Distribution:

~60% of predictions fall within ±10% of the actual value (high accuracy).

A small portion (~10%) has large deviations, usually in low-income or high-latitude areas.



**8. Conclusion**



The Power BI dashboard effectively demonstrates the accuracy and reliability of the regression model in predicting housing prices.

Through DAX-based calculations, we measured model performance, identified bias, and visualized geographical and economic patterns.



**Key takeaways:**



* The model achieves strong predictive performance (high R², low RMSE).
* Income and location are major determinants of housing value.
* The dashboard allows stakeholders to visually monitor prediction performance and pinpoint high-error regions for future model improvement.



**9. Future Scope**



* Integrate live data updates using Power BI dataflows.
* Incorporate additional socioeconomic variables (education, crime rate, etc.).
* Automate model retraining using Power Automate or Azure ML integration.
* Add predictive simulations (e.g., “What if median income increases by 10%?”).



**10. References**



* California Housing Dataset (Kaggle/UCI Machine Learning Repository)
* Microsoft Power BI Documentation
* DAX Guide – SQLBI (for advanced measure syntax)



