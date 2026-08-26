# Pakistan Weather Prediction using Machine Learning

A machine learning project for predicting average temperature (`tavg`) using historical weather data from Pakistan. The project covers data preprocessing, exploratory data analysis, feature engineering, model training, evaluation, and model comparison.

## 📌 Project Overview

The goal of this project is to build a regression model capable of predicting average temperature from historical weather-related features such as minimum and maximum temperature.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Jupyter Notebook

## 🔍 Workflow

1. Data Loading
2. Data Cleaning & Preprocessing
3. Exploratory Data Analysis
4. Feature Engineering
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Model Comparison
9. Best Model Selection

## 🤖 Models

The project experiments with machine learning regression techniques, including:

* Linear Regression
* Random Forest Regressor
* XGBoost Regressor

## 📊 Model Performance

The XGBoost model achieved excellent performance on the test dataset:

| Metric   |  Score |
| -------- | -----: |
| MAE      | 0.4561 |
| MSE      | 0.4565 |
| RMSE     | 0.6757 |
| R² Score | 0.9950 |

The high R² score indicates that the model explains approximately **99.5% of the variance** in the target temperature within the test data.

## 📈 Important Features

The analysis showed strong relationships between average temperature and:

* Maximum Temperature (`tmax`)
* Minimum Temperature (`tmin`)
* Temperature-related engineered features

## 📁 Project Structure

```text
Pakistan-Weather-Prediction/
│
├── Pakistan_Weather_Prediction1(1).ipynb
├── README.md
└── data/
    └── weather_dataset.csv
```

## 🚀 How to Run

Clone the repository:

```bash
git clone https://github.com/mwaseem-3594/Pakistan-Weather-Prediction.git
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```

Open the notebook:

```bash
jupyter notebook
```

Then run `Pakistan_Weather_Prediction.ipynb`.

## 💡 Key Takeaway

This project demonstrates an end-to-end machine learning regression workflow, from raw weather data preprocessing and visualization to model training, evaluation, and selection of a high-performing XGBoost model.

## 👨‍💻 Author

**Muhammad Waseem**
Machine Learning Engineer | AI Enthusiast | Data Science Student

* GitHub: https://github.com/mwaseem-3594
* LinkedIn: Add your LinkedIn profile here

---

⭐ If you find this project useful, consider giving the repository a star.

