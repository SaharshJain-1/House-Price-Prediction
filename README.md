# Boston House Price Prediction

This project demonstrates a machine learning approach to predict house prices using the Boston House Price dataset. The model is built using an XGBoost Regressor, a powerful and efficient gradient-boosting algorithm.

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Workflow](#workflow)
- [Dependencies](#dependencies)
- [Usage](#usage)
- [Model Performance](#model-performance)

## Project Overview

The goal of this project is to build a regression model that can accurately predict the median value of homes in various Boston suburbs. The process involves loading the dataset, understanding the relationships between different features, training a model, and evaluating its performance.

## Dataset

The project utilizes the Boston House Prices dataset, which is included in the `scikit-learn` library. It contains 506 instances and 14 attributes (13 features and 1 target).

### Attribute Information:
- **CRIM**: per capita crime rate by town
- **ZN**: proportion of residential land zoned for lots over 25,000 sq.ft.
- **INDUS**: proportion of non-retail business acres per town
- **CHAS**: Charles River dummy variable (= 1 if tract bounds river; 0 otherwise)
- **NOX**: nitric oxides concentration (parts per 10 million)
- **RM**: average number of rooms per dwelling
- **AGE**: proportion of owner-occupied units built prior to 1940
- **DIS**: weighted distances to five Boston employment centres
- **RAD**: index of accessibility to radial highways
- **TAX**: full-value property-tax rate per $10,000
- **PTRATIO**: pupil-teacher ratio by town
- **B**: 1000(Bk - 0.63)^2 where Bk is the proportion of black people by town
- **LSTAT**: % lower status of the population
- **price (Target)**: Median value of owner-occupied homes in $1000's

## Workflow
1.  **Import Dependencies**: Essential libraries like NumPy, Pandas, Matplotlib, Seaborn, and Scikit-learn are imported.
2.  **Load Data**: The Boston House Prices dataset is loaded from `sklearn.datasets`.
3.  **Data Preprocessing**: The data is loaded into a Pandas DataFrame, and the target 'price' column is added. The notebook checks for missing values and provides statistical descriptions.
4.  **Data Analysis**: A correlation matrix and a heatmap are generated to understand the relationships between different features.
5.  **Data Splitting**: The dataset is split into training (80%) and testing (20%) sets.
6.  **Model Training**: An `XGBoost Regressor` model is instantiated and trained on the training data.
7.  **Model Evaluation**: The model's performance is evaluated on both the training and test data using:
    - R-squared Error
    - Mean Absolute Error
8.  **Visualization**: A scatter plot is created to compare the actual prices with the prices predicted by the model.

## Dependencies

The following Python libraries are required to run this project:
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `xgboost`

You can install these dependencies using pip:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost
```

## Usage

1.  Clone the repository or save the `House Price Prediction.ipynb` file.
2.  Ensure you have Jupyter Notebook or a compatible environment (like Google Colab) installed.
3.  Open the notebook and run the cells sequentially to see the entire process from data loading to model evaluation.

## Model Performance

The model was evaluated on both the training and test data, with the following results:

**On Training Data:**
- **R-squared Error**: 0.973
- **Mean Absolute Error**: 1.145

**On Test Data:**
- **R-squared Error**: 0.912
- **Mean Absolute Error**: 1.992

The high R-squared values indicate that the model has learned the relationships in the data well and can explain a large portion of the variance.