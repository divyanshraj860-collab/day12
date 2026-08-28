x# Day 12 — Regression Modeling

## Teaching Machines to Predict Numbers

This project is part of my **Data Science learning journey — Day 12**, focused on **Regression Modeling**.

The goal of this project was to understand how machines can learn relationships between numerical variables and use those patterns to predict continuous values.

---

## Project Overview

In this project, I built a **Linear Regression model** using a house-price dataset.

The model uses:

* **Input (X):** `sqft_living`
* **Output (y):** `price`

The objective is to learn how the living area of a house is related to its price and use that relationship to make predictions.

---

## What I Learned

### 1. Input vs Output

I learned how to identify:

* **Feature/Input:** The information given to the model.
* **Target/Output:** The value the model needs to predict.

In this project:

```text
sqft_living → Input
price       → Output
```

### 2. Linear Regression

I trained a Linear Regression model using Scikit-learn.

The model tries to find the best-fitting straight line between the input and output values.

### 3. Predictions

After training, the model was used to predict house prices from unseen testing data.

I compared the:

```text
Actual Price
vs
Predicted Price
```

to understand how well the model performed.

### 4. Prediction Errors

I calculated the difference between actual and predicted values to understand where the model's predictions were inaccurate.

### 5. Model Coefficient

The regression coefficient helped me understand how a change in living area affects the predicted house price.

A positive coefficient indicates that larger living areas are associated with higher predicted prices.

---

## Model Evaluation

The model was evaluated using:

| Metric   | Purpose                                               |
| -------- | ----------------------------------------------------- |
| MAE      | Measures average absolute prediction error            |
| MSE      | Measures squared prediction error                     |
| RMSE     | Shows typical prediction error                        |
| R² Score | Measures how much variation is explained by the model |

These metrics helped me understand the accuracy and limitations of the regression model.

---

## Visualizations

The notebook includes visualizations for:

* Living Area vs House Price
* Linear Regression Prediction Line
* Actual vs Predicted Values
* Prediction Errors

These visualizations make it easier to understand how the model is learning from the data.

---

## Technologies Used

```text
Python
Pandas
NumPy
Matplotlib
Scikit-learn
Jupyter Notebook
```

---

## Dataset

The project uses `data.csv`, a house-price dataset containing information about different properties.

The dataset contains **4,600 rows and 18 columns**.

For this project, `sqft_living` was selected as the primary feature and `price` was used as the target.

---

## Project Structure

```text
Day12-Regression/
│
├── data.csv
└── data12.ipynb
```

---

## Key Takeaway

This project helped me understand the basic workflow of a regression problem:

```text
Load Data
    ↓
Select Features
    ↓
Split Data
    ↓
Train Model
    ↓
Make Predictions
    ↓
Analyze Errors
    ↓
Evaluate Model
```

Linear Regression showed me how a machine learning model can learn a numerical relationship from existing data and use it to make predictions on new data.

---

## Day 12 Progress

**Phase:** Regression Modeling

**Status:** Completed

### Next Step

Continue exploring more regression techniques, multiple features, and ways to improve model performance.
