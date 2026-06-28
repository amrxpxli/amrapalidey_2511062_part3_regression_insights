# Task 3 : Model Equations and Dummy Variable Encoding

## Dummy Variable Creation

The dataset contains categorical variables that cannot be used directly in a linear regression model. Therefore, categorical variables were converted into dummy (binary) variables.

For this analysis, the **region** variable was encoded using one-hot (dummy) encoding.

### Original Categories

- North
- South
- East
- West

### Dummy Variables Created

- Region_North
- Region_South
- Region_East

Each dummy variable is defined as:

- **1** if the observation belongs to that region
- **0** otherwise

For example:

| Region | Region_North | Region_South | Region_East |
|--------|--------------|--------------|-------------|
| North  | 1            | 0            | 0           |
| South  | 0            | 1            | 0           |
| East   | 0            | 0            | 1           |
| West   | 0            | 0            | 0           |

## Reference Category

The **West** region was selected as the **reference category**.

No dummy variable was created for West. Whenever all three dummy variables are equal to 0, the observation belongs to the West region.

Using one fewer dummy variable prevents perfect multicollinearity (also known as the **dummy variable trap**) and allows the regression model to estimate coefficients correctly.

---

## Multiple Regression Equation

The fitted regression model is:

Predicted Monthly Sales = 113378.4362
+ (1.1871 × Marketing Spend)
+ (28.0458 × Footfall)
− (67003.6212 × Average Discount Percentage)
+ (3079.5368 × Staff Count)
+ (2759.4797 × Inventory Availability Percentage)
− (2930.4258 × Competitor Distance)
+ (11476.0745 × Holiday Flag)
+ (10763.4293 × Customer Rating)

where:

- Marketing Spend = marketing expenditure
- Footfall = number of customer visits
- Average Discount Percentage = average discount offered
- Staff Count = number of employees
- Inventory Availability Percentage = percentage of inventory available
- Competitor Distance = distance to the nearest competitor
- Holiday Flag = 1 for holiday periods, 0 otherwise
- Customer Rating = average customer rating

# Task 8: Write Model Equations

## Model Equations

## Introduction

Regression analysis was performed to identify the business factors that influence monthly sales across retail stores. Two simple linear regression models and one multiple linear regression model were developed. The simple models evaluate the impact of individual variables, while the multiple regression model examines the combined effect of several business variables on monthly sales.

---

## 1. Simple Regression Equations

## Model 1: Marketing Spend

### Regression Equation

**Monthly Sales = 560777.3454 + (2.129575328 × Marketing Spend)**

### Explanation

* **Intercept (560777.3454):** Represents the estimated monthly sales when marketing spend is zero.
* **Marketing Spend Coefficient (2.1296):** Every one-unit increase in marketing spend is associated with an increase of approximately **2.13 units** in monthly sales. This suggests that investment in marketing contributes positively to store sales.

---

## Model 2: Footfall

### Regression Equation

**Monthly Sales = 447699.0327 + (35.64153092 × Footfall)**

### Explanation

* **Intercept (447699.0327):** Represents the estimated monthly sales when customer footfall is zero.
* **Footfall Coefficient (35.6415):** Each additional customer visiting the store is associated with an increase of approximately **35.64 units** in monthly sales. This indicates that customer traffic is a major driver of sales performance.

---

## 2. Multiple Regression Equation

### Final Regression Equation

**Monthly Sales =**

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

## 3. Explanation of Each Coefficient

| Variable                              |   Coefficient | Business Meaning                                                                                                                                                                         |
| ------------------------------------- | ------------: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Marketing Spend**                   |    **1.1871** | Increasing marketing spend is associated with higher monthly sales. Additional investment in marketing is expected to generate additional revenue.                                       |
| **Footfall**                          |   **28.0458** | Each additional customer entering the store is associated with an increase in monthly sales, making customer traffic one of the strongest drivers of revenue.                            |
| **Average Discount Percentage**       | **-67003.62** | Larger discounts are associated with lower monthly sales after accounting for other variables. This relationship was not statistically significant and should be interpreted cautiously. |
| **Staff Count**                       |   **3079.54** | Stores with more employees tend to generate higher monthly sales, likely due to improved customer service and operational efficiency.                                                    |
| **Inventory Availability Percentage** |   **2759.48** | Higher inventory availability reduces stock shortages and is associated with increased monthly sales.                                                                                    |
| **Competitor Distance (km)**          |  **-2930.43** | In this dataset, stores farther from competitors were associated with lower monthly sales. This result may reflect other location-specific factors and should be interpreted carefully.  |
| **Holiday Flag**                      |  **11476.07** | Holiday periods tend to increase monthly sales; however, this effect was not statistically significant in the final model.                                                               |
| **Customer Rating**                   |  **10763.43** | Higher customer satisfaction is associated with increased monthly sales, highlighting the importance of customer experience.                                                             |

---

## 4. Dummy Variables

To incorporate categorical information into the regression model, dummy variables were created.

The categorical variable selected was:

* **Region** *(or Store Type, depending on your workbook)*

Each category was converted into a binary variable where:

* **1** = Record belongs to that category
* **0** = Record does not belong to that category

This allows the regression model to estimate the effect of belonging to a particular category while keeping all other variables constant.

---

## 5. Reference Category

One category was intentionally omitted during dummy variable creation to avoid the **dummy variable trap** (perfect multicollinearity).

**Reference Category:**

* **West Region** *(Replace with the category you omitted in your dummy variables sheet.)*

All dummy variable coefficients are interpreted relative to this reference category.

For example, if **West** is the reference category, then the coefficient of **North** measures the expected difference in monthly sales between North-region stores and West-region stores, holding all other variables constant.

---

## 6. Final Model Selected

The **Multiple Linear Regression Model** was selected as the final model.

---

## 7. Reason for Selecting the Final Model

The multiple regression model was selected because it provides a more comprehensive understanding of the factors influencing monthly sales.

Compared with the simple regression models, the multiple regression model:

* Explained **82.53%** of the variation in monthly sales (**R² = 0.8253**).
* Considered multiple business factors simultaneously rather than evaluating one variable at a time.
* Identified several statistically significant drivers of sales, including marketing spend, footfall, staff count, inventory availability, competitor distance, and customer rating.
* Produced more accurate predictions by accounting for the combined effect of multiple operational and business variables.

From a business perspective, this model provides stronger support for decision-making because it helps management understand how different operational factors work together to influence store performance. It can be used to guide marketing investments, staffing decisions, inventory management, and customer experience initiatives to improve monthly sales.

---

## Conclusion

The regression analysis demonstrates that monthly sales are influenced by a combination of marketing, customer traffic, staffing, inventory management, customer satisfaction, and competitive factors. While simple regression models provide useful insights into individual variables, the multiple regression model offers a more accurate and practical representation of real-world business performance. Therefore, the multiple regression model is the preferred model for predicting monthly sales and supporting strategic business decisions.
