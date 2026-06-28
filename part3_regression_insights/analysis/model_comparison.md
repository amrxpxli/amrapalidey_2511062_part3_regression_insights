# Model Comparison

## Model 1: Simple Linear Regression

### Model Name

Simple Linear Regression using Footfall

### Variables Used

Dependent Variable

- monthly_sales

Independent Variable

- footfall

### R-Squared

R² = **0.7348**

This model explains approximately **73.48%** of the variation in monthly sales.

### Significant Variables

Footfall is statistically significant because its p-value is **1.25594 × 10⁻⁸⁹**, which is much smaller than 0.05.

### Business Usefulness

The model is useful because it clearly demonstrates that stores with higher customer footfall generally achieve higher monthly sales. It is easy to understand and communicate to business stakeholders.

### Limitations

This model considers only one independent variable and ignores other important business factors such as marketing spend, staffing levels, inventory availability, customer ratings, discounts, and competitor distance.

---

# Model 2: Multiple Linear Regression

### Variables Used

Dependent Variable

- monthly_sales

Independent Variables

- marketing_spend
- footfall
- avg_discount_pct
- staff_count
- inventory_availability_pct
- competitor_distance_km
- holiday_flag
- customer_rating

### R-Squared

R² = **0.8253**

The model explains approximately **82.53%** of the variation in monthly sales.

### Significant Variables

- Marketing Spend
- Footfall
- Staff Count
- Inventory Availability
- Competitor Distance
- Customer Rating

### Business Usefulness

The multiple regression model provides a more comprehensive understanding of monthly sales because it simultaneously evaluates several business factors. This makes it more suitable for strategic decision-making.

### Limitations

Although the model performs well, it does not include every factor that may influence sales, such as seasonal effects, local economic conditions, competitor pricing, promotional campaigns, or customer demographics.

---

# Overall Comparison

The multiple regression model performs better than the simple regression model.

Reasons:

- Higher R² (82.53% vs 73.48%)
- Includes multiple business drivers instead of only one
- Better predictive accuracy
- More useful for management decision-making

Therefore, the **multiple regression model is recommended** for forecasting monthly sales and identifying the key factors influencing store performance.