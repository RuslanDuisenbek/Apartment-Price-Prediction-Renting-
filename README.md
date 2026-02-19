Apartment Price Prediction — Polynomial Linear Regression (From Scratch)
Project Overview

This project implements a full machine learning pipeline for predicting apartment prices using:

Manual one-hot encoding

Polynomial feature engineering (degree = 2)

Linear regression via Normal Equation

Log-price transformation

Train/Test split evaluation

Error distribution analysis

All linear algebra is implemented manually using NumPy — no sklearn.LinearRegression is used for training.

Goal

To build a regression model that predicts apartment prices based on:

Number of rooms

Apartment size

Total floors in building

Region (categorical feature)

Key Concepts Implemented
1️⃣ Feature Engineering

Manual one-hot encoding for categorical region feature

Polynomial features (degree 2):

𝑥
𝑖
x
i
	​


𝑥
𝑖
2
x
i
2
	​


𝑥
𝑖
𝑥
𝑗
x
i
	​

x
j
	​


Bias (intercept) term added manually

2️⃣ Model Training (Normal Equation)

Model is trained using:

𝜃
=
(
𝑋
𝑇
𝑋
)
+
𝑋
𝑇
𝑦
θ=(X
T
X)
+
X
T
y

where:

𝑋
X — design matrix

𝑦
y — target vector

𝜃
θ — learned coefficients

+
+
 — Moore–Penrose pseudoinverse

3️⃣ Log-Transformation Model

To better capture multiplicative relationships in housing prices:

log
⁡
(
𝑝
𝑟
𝑖
𝑐
𝑒
)
=
𝑋
𝜃
log(price)=Xθ

Final price prediction:

𝑝
𝑟
𝑖
𝑐
𝑒
=
𝑒
𝑋
𝜃
price=e
Xθ

This improves stability and reduces extreme errors.

Model Performance
Model	R² (Test)
Linear Polynomial (deg=2)	~0.71
Log-Polynomial (deg=2)	~0.68

Majority of predictions fall within 10–20% error

Log model reduces extreme outliers

Error distribution analyzed using histograms

Error Analysis

Absolute error

Percentage error

Distribution of percentage error

True vs Predicted comparison

Manual single-apartment prediction

Example:

True price: 250,000
Predicted price: 259,402
Error: ~3.7%

Project Structure
├── LinearRegression.ipynb
├── dataset.csv
├── README.md

Technologies Used

Python

NumPy

Pandas

Matplotlib

Scikit-learn (only for train_test_split)

How to Run

Install dependencies:

pip install numpy pandas matplotlib scikit-learn


Open notebook:

jupyter notebook LinearRegression.ipynb


Run all cells.

What Makes This Project Different?

✔ Regression implemented from scratch
✔ Manual feature engineering
✔ Manual normal equation
✔ Log-model comparison
✔ Error distribution analysis
✔ Single-sample prediction pipeline

This is not just a “model fit” — it demonstrates full understanding of regression mechanics.

Future Improvements

Add Floor and Floor/TotalFloors ratio

Add regularization (Ridge regression)

Perform k-fold cross-validation

Add feature scaling

Author

Ruslan Duisenbek
Information Systems Student
Focus: Machine Learning & Applied AI