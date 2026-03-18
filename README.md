Diabetes Progression Prediction using Deep Learning (ANN)
📌 Overview

This project focuses on predicting the progression of diabetes using a Deep Learning model built with an Artificial Neural Network (ANN).
The goal is to analyze how different medical attributes influence disease progression and provide meaningful insights for healthcare decision-making.

🎯 Objectives

Build a predictive model using Deep Learning

Analyze relationships between medical features and diabetes progression

Improve model performance through experimentation

Deliver insights useful for healthcare professionals

📊 Dataset

Source: sklearn.datasets.load_diabetes()

Features: 10 baseline variables (age, BMI, blood pressure, etc.)

Target: Disease progression measure

⚙️ Tech Stack

Python 🐍

NumPy & Pandas

Matplotlib & Seaborn

Scikit-learn

TensorFlow / Keras

🔍 Project Workflow
1️⃣ Data Preprocessing

Loaded dataset from sklearn

Checked and handled missing values

Feature normalization using StandardScaler

2️⃣ Exploratory Data Analysis (EDA)

Visualized feature distributions

Correlation heatmaps

Feature vs target relationship analysis

3️⃣ Model Building

Built ANN with:

Input layer

Hidden layer(s) with ReLU activation

Output layer (Regression)

4️⃣ Model Training

Train-test split (80/20)

Loss Function: Mean Squared Error (MSE)

Optimizer: Adam

5️⃣ Model Evaluation

Mean Squared Error (MSE)

R² Score

6️⃣ Model Improvement

Hyperparameter tuning

Tried different architectures

Improved accuracy and reduced loss

📈 Results
Metric	Value

MSE	3154.7257543742976

R² Score	0.4156083918282971

(Update with your actual results)

📊 Sample Visualizations

Feature distribution plots

Correlation heatmap

Prediction vs Actual graph

🧠 Key Insights

BMI and blood pressure show strong correlation with diabetes progression

Proper normalization significantly improves ANN performance

Model tuning leads to noticeable accuracy improvement
