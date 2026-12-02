# Apple Stock Price Predictor

## 1. Project Overview

This project focuses on predicting Apple's (AAPL) next-day stock closing price using historical stock market data and Machine Learning techniques.

The project uses Python, Yahoo Finance data, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn to perform data analysis, feature engineering, model training, and evaluation.

## 2. Objectives

- Collect historical stock market data.
- Perform data cleaning and exploratory data analysis (EDA).
- Engineer relevant features using daily returns and moving averages.
- Build a Linear Regression model.
- Compare Machine Learning predictions against simple baseline models.
- Evaluate model performance using appropriate regression metrics.

## 3. Dataset

- **Stock:** Apple Inc. (AAPL)
- **Data source:** Yahoo Finance
- **Period:** January 2020 – December 2025
- **Total records:** 1,508
- **Features:** Open, High, Low, Close, Volume, Dividends, and Stock Splits.

## 4. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- yfinance

## 5. Project Workflow

1. Data collection using Yahoo Finance.
2. Data inspection and cleaning.
3. Exploratory Data Analysis (EDA).
4. Feature engineering:
   - Daily Returns
   - 5-day Moving Average
   - 10-day Moving Average
   - 20-day Moving Average
5. Time-based training and testing split (80/20).
6. Model training using Linear Regression.
7. Model evaluation using MAE, RMSE, and R².
8. Baseline comparison.
9. Return-based prediction and final model comparison.

## 6. Model Performance

The following models were evaluated on the test dataset:

| Model                      |      MAE |     RMSE |       R² |
| -------------------------- | -------: | -------: | -------: |
| Return Linear Regression   | 2.687517 | 4.053766 | 0.973132 |
| Naive Baseline             | 2.695621 | 4.055885 | 0.973104 |
| Zero Return Baseline       | 2.695621 | 4.055885 | 0.973104 |
| Original Linear Regression | 3.782335 | 5.131428 | 0.956948 |

**Best-performing model:** Return Linear Regression.

It achieved the lowest MAE and RMSE and the highest R² score among the evaluated approaches.

However, its improvement over the Naive Baseline was very small. Further validation is required before concluding that it provides meaningful predictive power.

## 7. Conclusion

This project demonstrated how Machine Learning techniques can be applied to historical stock market data to predict next-day closing prices.

The experiments showed that Return Linear Regression performed slightly better than the Naive Baseline, while the original Linear Regression model performed worse than the baseline.

An important lesson from this project is that a Machine Learning model should always be compared against a simple baseline to determine whether it provides genuine improvement.

## 8. Limitations and Future Improvements

Stock prices are influenced by several unpredictable factors, including market sentiment, economic conditions, company announcements, and global events. These factors were not included in this project.

Future improvements could include:

- Random Forest and XGBoost models.
- LSTM neural networks.
- Additional technical indicators.
- External financial and economic data.
- Walk-forward validation.

## 9. Disclaimer

This project is for educational purposes only. It does not provide financial advice or guarantee accurate predictions of future stock prices.
