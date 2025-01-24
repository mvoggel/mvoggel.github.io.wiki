# Overview:
A long short-term memory (LSTM)-based bot designed to predict stock trends and automate investments by learning from historical data and patterns in stock movements. They are stored in recurrent neural networks that contain the separate sources of data I used in this model. The bot integrates with APIs like Yahoo Finance and Alpaca to fetch data and execute trades, and learns to improve over time.

## Technical Write-Up:

### [You can access a copy of my code here!](https://github.com/mvoggel/LSTM-Stocks)

Developed using Python with TensorFlow and Keras for deep learning.
Implemented time-series forecasting techniques to predict stock prices and calculate metrics such as Moving Average (MA50) and Relative Strength Index (RSI).
Evaluated model performance using mean squared error (MSE) and root mean squared error (RMSE).

```OUTLINE OF TOOL:

investment_bot/ 
│
├── pycache/
│
├── data_loader.py    # Fetches stock data using Yahoo Finance API, stores in DataFrame
├── feature_engineering.py     # Executes features like pulling SEC data, news, and macro trends, stores in neurons
├── main.py         # Orchestrates pipeline: loads data, builds LSTM, trains, predicts stock prices, and outputs results sequentially
├── model.py          # Builds, trains, and predicts stock prices using an LSTM neural network
├── config.py             # Configuration file
├── utils.py             #  Merges and scales stock data for unified analysis across multiple sources.
├── requirements.txt          # Dependencies file
└── README.md                 # Project documentation and roadmap
```




## Implementation:

Collected and preprocessed data from Yahoo Finance.
Built an LSTM model to analyze sequential stock price data.
Automated rebalancing using Alpaca API and Python scripts triggered via Windows Task Scheduler.


```mermaid
graph LR;
    A[Start] -->|Load Symbols| B[Define stock symbols]

    subgraph Data_Collection[Data Collection]
        B -->|Fetch Stock Data| C[Get stock prices from yfinance]
        B -->|Fetch Features| D[Get SEC, Sentiment, Macro data]
    end

    C -->|Merge Data| E[Merge Stock Data with Features]
    D -->|Merge Data| E

    E -->|Scale and Split Data| F[Normalize and Train-Test Split]

    %% Force Snaking to Second Row Using Reversed Links
    F --> G[Create 60-day LSTM sequences]
    G --> H[Define LSTM Layers]
    H --> I[Train LSTM for Each Stock]

    %% Snaking Back to Left Side
    I --> J[Predict Stock Prices]
    J --> K[Convert Back to Real Prices]
    K --> L[Compare Predictions vs Actual]

    %% Reverse direction explicitly
    L -.->|Loop Back| F

    %% End connection
    L --> N[End]

    style A fill:#ffcc00,stroke:#333,stroke-width:2px;
    style N fill:#ffcc00,stroke:#333,stroke-width:2px;
    style Data_Collection fill:#e3f2fd,stroke:#333,stroke-width:2px;
```


## Results/Screenshots/Conclusions:

Model achieved consistent predictions for short-term trends.
Reduced human intervention in portfolio management.
Visualized performance metrics and model predictions using Matplotlib.