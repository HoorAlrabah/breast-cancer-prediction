# Breast Cancer Prediction using Machine Learning

## Overview

This project applies machine learning techniques to classify breast cancer tumors as **benign (0)** or **malignant (1)** using real-world diagnostic data.

The project includes full data preprocessing, exploratory data analysis (EDA), model comparison, and hyperparameter tuning.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib & Seaborn
* Scikit-learn


## Dataset

The dataset contains features describing tumor characteristics such as:

* Mean texture
* Mean perimeter
* Mean area
* Mean smoothness

These features are used to predict tumor diagnosis.


## Project Workflow

### 1. Data Preprocessing

* Loaded dataset using Pandas
* Removed unnecessary index column
* Handled missing values using mean imputation

### 2. Exploratory Data Analysis (EDA)

* Visualized diagnosis distribution
* Generated correlation heatmap

### 3. Feature Engineering

* Split data into training and testing sets
* Applied feature scaling using StandardScaler

### 4. Model Training

Two models were trained and compared:

* Logistic Regression
* Random Forest

### 5. Model Evaluation

* Accuracy score
* Classification report
* Confusion matrix
* ROC curve & AUC score

### 6. Model Selection

The best-performing model was selected based on accuracy.

### 7. Hyperparameter Tuning

* Applied GridSearchCV on Random Forest
* Optimized parameters such as:

  * n_estimators
  * max_depth
  * min_samples_split

## Results

* Compared multiple models to find the best performer
* Improved model performance using hyperparameter tuning
* Visualized results using confusion matrix and ROC curve




## Project Structure


breast-cancer-prediction/
│── code.py
│── Breast_cancer_data.csv
│── README.md

## Key Skills Demonstrated

* Data preprocessing & cleaning
* Exploratory data analysis (EDA)
* Machine learning model training
* Model evaluation & comparison
* Hyperparameter tuning (GridSearchCV)


## Author

Hoor Alrobah
