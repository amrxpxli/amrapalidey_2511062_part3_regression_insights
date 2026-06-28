# Residual Analysis

## Overview

The final multiple regression model was used to predict monthly sales for each observation in the dataset. Predicted values were calculated using the regression equation, and residuals were computed as:

**Residual = Actual Monthly Sales − Predicted Monthly Sales**

A positive residual indicates that the actual sales were higher than the predicted sales (under-prediction), while a negative residual indicates that the predicted sales were higher than the actual sales (over-prediction).

---

# Final Regression Model

The regression equation used for prediction is:

**Predicted Monthly Sales =**

113378.4362

* (1.187131239 × Marketing Spend)

* (28.04575812 × Footfall)

− (67003.62122 × Average Discount Percentage)

* (3079.536793 × Staff Count)

* (2759.479667 × Inventory Availability Percentage)

− (2930.425764 × Competitor Distance)

* (11476.07448 × Holiday Flag)

* (10763.42927 × Customer Rating)

---

# Predicted Sales and Residual Calculation

For every record:

* **Predicted Sales** were calculated using the regression equation above.
* **Residual = Actual Sales − Predicted Sales**

Positive residuals indicate that the model underestimated sales, whereas negative residuals indicate that the model overestimated sales.

---

# Largest Positive Residuals (Model Under-Predicted)

| Rank | Record   |  Actual Sales | Predicted Sales |        Residual |
| ---- | -------- | ------------: | --------------: | --------------: |
| 1    | Record 1 | **799046.94** | **693891.9911** | **105154.9489** |
| 2    | Record 2 | **713611.16** | **611114.5645** | **102496.5955** |
| 3    | Record 3 | **787715.51** | **689522.3857** | **98193.12434** |
| 4    | Record 4 | **735509.40** | **640845.9306** | **94663.46941** |
| 5    | Record 5 | **870937.40** |   **777625.94** | **93311.46004** |


### Business Interpretation

These stores achieved significantly higher sales than predicted by the model. This suggests that there are additional factors influencing sales that were not included in the regression model.

Possible explanations include:

* Successful local marketing campaigns
* Seasonal demand or festivals
* Strong customer loyalty
* High-performing store managers or staff
* Better product assortment
* Local events increasing customer traffic

These stores performed better than expected, indicating opportunities to identify best practices that could be replicated across other stores.

---

# Largest Negative Residuals (Model Over-Predicted)

| Rank | Record   |   Actual Sales |  Predicted Sales |          Residual |
| ---- | -------- | -------------: | ---------------: | ----------------: |
| 1    | Record 1 | **595,467.60** | **720,601.0850** | **-125,133.4850** |
| 2    | Record 2 | **627,171.90** | **744,962.3733** | **-117,790.4733** |
| 3    | Record 3 | **685,379.08** | **795,753.7373** | **-110,374.6573** |
| 4    | Record 4 | **658,920.30** | **768,519.3212** | **-109,599.0212** |
| 5    | Record 5 | **641,865.03** | **735,466.0445** |  **-93,601.0145** |

### Business Interpretation

These stores generated lower sales than predicted by the model. This suggests that some negative influences affecting store performance were not captured by the available variables.

Possible explanations include:

* Temporary stock shortages
* Poor customer service
* Operational issues
* Local competition
* Weather conditions
* Construction or accessibility issues
* Reduced customer demand

These stores may require additional investigation to identify operational or external factors responsible for the lower-than-expected sales.

---

# Overall Residual Analysis

The residuals contain both positive and negative values, indicating that the regression model does not consistently overestimate or underestimate monthly sales.

The final multiple regression model achieved an **R-squared value of 0.8253**, meaning that approximately **82.53% of the variation in monthly sales** is explained by the variables included in the model. This indicates that the model has strong predictive performance.

However, the presence of large residuals for some observations suggests that additional factors not included in the model may influence store performance. These may include seasonal effects, promotional campaigns, local economic conditions, store layout, customer demographics, or competitor pricing.

---

# Under-Prediction vs. Over-Prediction

* **Positive residuals** indicate stores where the model **under-predicted** sales because actual sales exceeded the predicted values.
* **Negative residuals** indicate stores where the model **over-predicted** sales because predicted sales were higher than actual sales.

Overall, the residuals appear to be distributed on both sides of zero, suggesting that the model is reasonably well balanced and does not exhibit a consistent bias toward over-prediction or under-prediction.

---

# Conclusion

The residual analysis indicates that the multiple regression model provides a good overall fit while still leaving room for improvement. Most variation in monthly sales is successfully explained by the selected predictors, but the largest residuals highlight stores where unique business conditions may exist.

Future improvements to the model could include additional variables such as promotional activities, seasonal trends, regional economic indicators, store size, and customer demographics to further improve prediction accuracy.
