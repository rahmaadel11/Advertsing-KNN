# Advertising Click Prediction using KNN

## Project Overview
This project uses Machine Learning to predict whether a user will click on an advertisement based on their demographic information and online behavior.

## Dataset
- Number of Rows: 1000
- Number of Features: 5
- Target: `Clicked on Ad`
- Problem Type: Binary Classification

## Features
- Daily Time Spent on Site
- Age
- Area Income
- Daily Internet Usage
- Male

## Technologies & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Data Loading and Inspection
2. Data Cleaning
3. Exploratory Data Analysis
4. Feature Selection
5. Train-Test Split
6. Feature Scaling using StandardScaler
7. KNN Model Training
8. Model Evaluation
9. Best K Selection

## Model Performance

- Algorithm: K-Nearest Neighbors (KNN)
- Best Tested K: 17
- Accuracy: 97.5%

### Accuracy vs K

The following graph shows the accuracy for different K values.

![KNN Accuracy Graph](knn_accuracy.png)

### Classification Report

| Metric | Class 0 | Class 1 |
|---|---:|---:|
| Precision | 0.96 | 0.99 |
| Recall | 0.99 | 0.96 |
| F1-score | 0.98 | 0.97 |

## Conclusion
The KNN classifier achieved 97.5% accuracy on the test dataset, showing strong performance in predicting whether users click on advertisements.

## How to Run
1. Clone this repository.
2. Install the required libraries.
3. Open the Jupyter Notebook.
4. Run all cells.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```
