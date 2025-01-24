# Overview:
A bot to automate stock investments by analyzing market data and implementing a Random Forest model for decision-making, focusing on ROI optimization. I utilized the Alpaca Trading API connection in order to execute trades using Paper Trading. This model is packaged and executed in a batch file, which executes in a scheduled process on my local computer. 

## Technical Write-Up:

Features integration with Alpaca API for real-time data and trading.
Automated daily operations through Task Scheduler.
Implemented preemptive wash trade prevention and fractional order adjustments. This would be to be in accordance with trading compliance, and would serve to better simulate a real trading bot. 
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

<img src="https://github.com/mvoggel/mvoggel.github.io/blob/main/images/investment_bot_rf_alpaca.png" alt="Alpaca Trading API Trades" width="45%" style="border: 2px solid black;">

<img src="https://github.com/mvoggel/mvoggel.github.io/blob/main/images/investment_bot_rf.png" alt="Batch Screenshot" width="35%" style="border: 2px solid black;">

