# Overview:
A bot to automate stock investments by analyzing market data and implementing a Random Forest model for decision-making, focusing on ROI optimization. I utilized the Alpaca Trading API connection in order to execute trades using Paper Trading. This model is packaged and executed in a batch file, which executes in a scheduled process on my local computer. 

## Technical Write-Up:

Features integration with Alpaca API for real-time data and trading.
Automated daily operations through Task Scheduler.
Implemented preemptive wash trade prevention and fractional order adjustments. This would be to be in accordance with trading compliance, and would serve to better simulate a real trading bot. 
Code setup
```OUTLINE OF TOOL:

investment_bot/ 
│
├── data/
│   ├── historical_data.csv  # Store downloaded historical data, will update when data collection is complete.
│
├── scripts/
│   ├── data_collection.py    # Script for collecting and updating data
│   ├── model_training.py     # Script for training and updating the model
│   ├── prediction.py         # Script for making predictions and executing trades
│   ├── rebalance.py          # Script for rebalancing the portfolio
│   ├── config.py             # Configuration file
|   ├── model.pkl             # Model package 
│
├── logs/
│   ├── bot.log               # Log file to track operations
│
├── main.py                   # Main script to run the entire process
├── requirements.txt          # Dependencies file
└── README.md                 # Project documentation
```



## Implementation:

### [You can access a copy of my code here!](https://github.com/mvoggel/alpaca-trading/tree/main/investment_bot)
Daily script fetches market data, trains the Random Forest model, and rebalances portfolios.
Incorporated MA50 and RSI as key indicators.
Used Python logging for error handling and tracking performance. 

Code used: Python 

Libraries: **sklearn, pandas, yfinance, and the alpaca_trade_api**

## Results/Screenshots/Conclusions:

Successfully executed trades on Alpaca’s paper trading account on a daily basis (runs at 9am). This will rebalance itself accordingly based on previous year's marketing data. If nothing is needed, it will automatically quit the execution. 
Demonstrated profitability in backtesting (~5% ROI over 3 months of consistently running!) 
Added live reporting and visualization for decision transparency, will be added in a separate wiki. 


***

Executing Recent Orders

<img src="https://github.com/mvoggel/mvoggel.github.io/blob/main/images/investment_bot_rf_alpaca.png" alt="Alpaca Trading API Trades" width="80%" style="border: 2px solid black;">

Command Line log of subprocesses successfully rebalancing portfolio: 
<img src="https://github.com/mvoggel/mvoggel.github.io/blob/main/images/investment_bot_rf.png" alt="Batch Screenshot" width="65%" style="border: 2px solid black;">

