# Car Price Prediction

## Project Overview

Car Price Prediction is a Machine Learning project that predicts the selling price of a used car based on various features such as vehicle age, fuel type, transmission type, kilometers driven, and ownership history.

The objective of this project is to build a predictive model that helps estimate the market value of a car accurately.

## Problem Statement

Determining the correct selling price of a used car can be challenging due to multiple influencing factors. This project uses historical car data and machine learning techniques to predict car prices and assist buyers and sellers in making informed decisions.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook / Google Colab

## Dataset Features

The dataset includes information such as:

* Car Name
* Year
* Selling Price
* Present Price
* Kilometers Driven
* Fuel Type
* Seller Type
* Transmission
* Owner

## Project Workflow

### 1. Data Collection

* Load and inspect the dataset.
* Understand feature distributions.

### 2. Data Preprocessing

* Handle missing values.
* Convert categorical variables into numerical format.
* Feature engineering.

### 3. Exploratory Data Analysis (EDA)

* Analyze relationships between features.
* Visualize trends and correlations.

### 4. Model Building

* Train machine learning models.
* Split data into training and testing sets.
* Evaluate model performance.

### 5. Prediction

* Predict car prices using the trained model.

## Machine Learning Algorithms Used

* Linear Regression
* Random Forest Regressor
* Decision Tree Regressor

## Evaluation Metrics

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

## Key Insights

* Vehicle age significantly impacts resale value.
* Cars with lower mileage generally have higher selling prices.
* Fuel type and transmission influence market value.
* Random Forest often provides better prediction accuracy than simple linear models.

## Project Structure

Car-Price-Prediction/

├── Car_Price_Prediction.ipynb

├── car_data.csv

├── README.md

├── model.pkl

└── images/

## How to Run

1. Clone the repository.

2. Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Open the notebook:

```bash
jupyter notebook Car_Price_Prediction.ipynb
```

4. Run all cells to reproduce the results.

## Future Enhancements

* Deploy the model using Flask or Streamlit.
* Integrate real-time vehicle listings.
* Improve accuracy using advanced ensemble models.

## Author

Nettem Rakesh 
