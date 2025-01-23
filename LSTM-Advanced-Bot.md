# Overview:
A long short-term memory (LSTM)-based bot designed to predict stock trends and automate investments by learning from historical data and patterns in stock movements. The bot integrates with APIs like Yahoo Finance and Alpaca to fetch data and execute trades.

## Technical Write-Up:

### [You can access a copy of my code here!](https://github.com/mvoggel/LSTM-Stocks)

Developed using Python with TensorFlow and Keras for deep learning.
Implemented time-series forecasting techniques to predict stock prices and calculate metrics such as Moving Average (MA50) and Relative Strength Index (RSI).
Evaluated model performance using mean squared error (MSE) and root mean squared error (RMSE).
## Implementation:

Collected and preprocessed data from Yahoo Finance.
Built an LSTM model to analyze sequential stock price data.
Automated rebalancing using Alpaca API and Python scripts triggered via Windows Task Scheduler.

## Results/Screenshots/Conclusions:

Model achieved consistent predictions for short-term trends.
Reduced human intervention in portfolio management.
Visualized performance metrics and model predictions using Matplotlib.