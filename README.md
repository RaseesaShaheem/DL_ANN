## Diabetes Prediction Using Artificial Neural Network

## Overview

This project uses an Artificial Neural Network (ANN) to predict diabetes progression using the Diabetes dataset from sklearn. The model is trained, evaluated, and improved through tuning of architecture and hyperparameters.

## Dataset

Source: sklearn.datasets.load_diabetes

Type: Regression dataset

Target: Disease progression

## Steps Performed

## 1. Loading and Preprocessing

Loaded the Diabetes dataset from sklearn

Checked for missing values (none found)

Normalized features using StandardScaler

## 2. Exploratory Data Analysis (EDA)

Analyzed distribution of features and target variable

Visualized relationships between features target

## 3. ANN Model Building

Designed a simple ANN with one hidden layer

Used ReLU activation for hidden layers

Used Linear activation for output layer

## 4. Model Training

Used Mean Squared Error as loss function

Used Adam optimizer

Trained the model for multiple epochs

## 5. Model Evaluation

Evaluated model using:

Mean Squared Error (MSE)

R² Score

## 6. Model Improvement

Added an extra hidden layer

Increased number of neurons

Used Dropout to reduce overfitting

Achieved improved MSE and R² score

## Conclusion

The improved ANN model shows better performance after architectural tuning and is suitable for predicting diabetes progression.
