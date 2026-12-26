# Assignment-6-Linear-Regression-dec-16

Mobile Price Prediction Using Linear Regression
📌 Project Overview
This project focuses on predicting mobile phone prices using Machine Learning and Linear Regression.

Mobile phone prices depend on various hardware specifications, such as RAM, battery capacity, camera quality, pixel resolution, and other technical features.

The objective of this project is to analyze these specifications, identify the most relevant features, build a Linear Regression model, and predict mobile phone prices based on the available dataset.

🎯 Objectives
Explore and understand the mobile price dataset.
Perform Exploratory Data Analysis (EDA).
Identify the features most correlated with mobile prices.
Visualize relationships between hardware specifications and prices.
Prepare the dataset for Machine Learning.
Build and train a Linear Regression model.
Predict mobile phone prices using test data.
Evaluate model performance using regression metrics.
📂 Project Structure

text
Mobile-Price-Prediction/
│
├── Mobile_Price.csv
├── Mobile_Price_Prediction.ipynb
├── README.md
└── requirements.txt
🛠️ Technologies Used
The following tools and libraries are used:

Python – Programming language.
Pandas – Data manipulation and analysis.
NumPy – Numerical computations.
Matplotlib – Data visualization.
Seaborn – Statistical data visualization.
Scikit-learn – Machine Learning and model evaluation.
Jupyter Notebook – Development environment.
📊 Project Workflow
1. Exploratory Data Analysis (EDA)
The dataset is explored to understand its structure and identify important patterns.

Tasks performed:

Inspect dataset shape, columns, and data types.
Check for missing values.
Generate statistical summaries.
Create a correlation heatmap.
Identify the top four features correlated with Price.
Create scatter plots to visualize relationships between selected features and Price.
2. Data Preparation
The dataset is prepared for model training.

Select the top four features based on their correlation with Price.
Define independent variables (X).
Define the dependent variable (y).
Split the dataset into training and testing sets.
Train-Test Split:

Training data: 80%
Testing data: 20%
Random state: 42
3. Model Building and Training
A Linear Regression model is created using Scikit-learn.


python
from sklearn.linear_model import LinearRegression

# Create the model
lr_model = LinearRegression()

# Train the model
lr_model.fit(X_train, y_train)
The model learns the relationship between the selected mobile specifications and their corresponding prices.

4. Model Prediction
The trained model predicts mobile prices using the testing dataset.


python
y_pred = lr_model.predict(X_test)
Actual and predicted prices are compared to understand the model's prediction accuracy.

5. Model Evaluation
The model is evaluated using the following performance metrics:


Metric	Description
R² Score	Measures how well the model explains the variance in mobile prices.
MAE	Measures the average absolute difference between actual and predicted prices.
MSE	Measures the average squared difference between actual and predicted prices.
The model coefficients and intercept are also examined to understand the relationship between the selected features and mobile prices.

📈 Visualizations
The project includes the following visualizations:

Correlation Heatmap – Identifies relationships between numerical features.
Feature Correlation Bar Plot – Displays the top four features correlated with Price.
Scatter Plots – Shows relationships between selected features and mobile prices.
Actual vs Predicted Plot – Compares actual mobile prices with m
