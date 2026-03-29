# Aircraft Wing Performance Measurement Using Machine Learning

#Overview
Every airfoil has unique aerodynamic properties which are governed by its shape. This project aims to predict an airfoils aerodynamic performance with the help of Machine Learning Algorithms.

#Objective 
-to develop a Machine Learning program that successfully predicts airfoils aerodynamic performance
-to understand dependency of output variables on airfoil parameters
-to reduce the usage of expensive simulation technology

#Dataset Used - UCI Airfoil Self Noise Dataset

#Requirements
-download all libraries (pandas, numpy, matplotlib.pyplot, sklearn.model_selection, sklearn.linear_model, sklearn.metrics)
-run: 
python main.py

#Workflow

 1. Data Collection
- Loaded dataset from UCI repository
- Structured raw data into a usable format

 2. Data Preprocessing
- Assigned column names
- Checked for missing values
- Split data into training and testing sets

 3. Model Building
- Implemented Linear Regression model
- Trained model on training dataset

 4. Model Evaluation
- Evaluated performance using:
  - Mean Squared Error (MSE)
  - R² Score

 5. Visualization
- Compared actual vs predicted values
- Used scatter plots for performance analysis

#Results
Model achieves good prediction accuracy with R² score. Aerodynamics properties of the wing/airfoil is predicted.

#Limitations
- Linear Regression may not capture complex nonlinear relationships
- Dataset size is limited
- Real-world aerodynamics involves more variables
