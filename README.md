# Linear-Regression-From-Scratch
A complete implementation of Linear Regression using Gradient Descent without using scikit-learn's LinearRegression class.
# Linear Regression From Scratch using NumPy

This project implements **Linear Regression from scratch** using **NumPy** without using `sklearn.linear_model.LinearRegression` for training.

The objective of this project is to understand how Linear Regression works internally by implementing Gradient Descent, parameter updates, prediction, and evaluation manually.

![Loss Curve](images/loss_curve.png)

---

## Features

- Linear Regression implemented from scratch
- Gradient Descent optimization
- Mean Squared Error (MSE) Loss
- R² Score implementation
- Prediction using trained model
- Loss tracking during training
- Weight and Bias convergence visualization
- Comparison with Scikit-Learn implementation

---

## Technologies Used

- Python
- NumPy
- Matplotlib
- Scikit-Learn (only for comparison)

---

## Project Structure

```
Linear-Regression-From-Scratch/
│
├── linear_regression.py
├── Linear_Regression_From_Scratch.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── images/
```

---

## Results

The model successfully learns the equation:

```
y = 2x + 1
```

Final Output:

```
Weight : 2.0
Bias   : 1.0
Prediction for X = 6 : 13.0
R² Score : 1.0
```

The implementation produces results comparable to Scikit-Learn's Linear Regression model.

---

## What I Learned

Through this project, I learned:

- Linear Regression
- Features and Target Variables
- Weight and Bias
- Gradient Descent
- Learning Rate
- Mean Squared Error (MSE)
- Partial Derivatives
- R² Score
- Model Training (`fit`)
- Model Prediction (`predict`)
- Comparing custom implementation with Scikit-Learn

---

## Future Improvements

- Multiple Linear Regression
- Early Stopping
- Model Serialization
- Real-world Dataset Testing

---

## Author

**Arnav Soni**

Learning Machine Learning by implementing algorithms from scratch.
