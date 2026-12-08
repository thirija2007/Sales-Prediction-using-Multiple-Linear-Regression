# Sales-Prediction-using-Multiple-Linear-Regression

## 1. Project Overview
This project uses Multiple Linear Regression, a Machine Learning algorithm, to predict sales using the Sample Superstore dataset. It analyzes the relationship between Quantity, Discount, Profit and Sales.

## 2. Objective
- To predict sales using multiple independent variables.
- To understand Multiple Linear Regression.
- To train and test a Machine Learning model.
- To evaluate model performance using MAE and R2 Score.

## 3. Dataset
Dataset Name: Sample - Superstore.csv

The dataset contains sales-related information about products and customer orders.

**Selected Columns:**
- Quantity
- Discount
- Profit
- Sales

**Independent Variables (X):** Quantity, Discount, Profit

**Dependent Variable (Y):** Sales

## 4. Project Workflow
1. Import required libraries.
2. Load the dataset using Pandas.
3. Explore the dataset using head(), info(), shape and columns.
4. Check missing values.
5. Select independent and dependent variables.
6. Split the dataset into training and testing data.
7. Train the Multiple Linear Regression model.
8. Predict sales values.
9. Evaluate the model using MAE and R2 Score.
10. Visualize actual and predicted sales using Matplotlib.

## 5. Project Structure

Multiple-Linear-Regression/
- Sample - Superstore.csv
- Multiple_Linear_Regression.ipynb
- README.md

## 6. How to Run

1. Install Python.
2. Install the required libraries.

```bash
pip install pandas scikit-learn matplotlib
```

3. Open Jupyter Notebook.
4. Load the Python notebook.
5. Keep the dataset in the same folder as the notebook.
6. Run all the cells.

## 7. Technologies Used
- Python – Programming Language
- Pandas – Data Handling
- Scikit-learn – Machine Learning
- Matplotlib – Data Visualization
- Jupyter Notebook – Development Environment

## 8. Model Evaluation
- Mean Absolute Error (MAE)
- R2 Score

These metrics are used to measure the prediction performance of the model.

## 9. Conclusion
This project demonstrates Multiple Linear Regression for sales prediction using Quantity, Discount and Profit. The model is trained and tested using the Superstore dataset, and its performance is evaluated using MAE and R2 Score.
