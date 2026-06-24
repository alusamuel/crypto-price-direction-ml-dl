# Crypto Price Direction ML vs DL Final Project

## Project Title
Predicting Cryptocurrency Price Direction Using Traditional Machine Learning and Deep Learning

## Problem
This project predicts whether BTC/USDT will close higher or lower in the next candle using Binance OHLCV market data and engineered technical features.

## Why This Problem Matters
Short-term cryptocurrency trading is noisy and risky. Many traders rely on indicators such as RSI, MACD, moving averages, volatility, and volume. This project tests whether those features contain enough predictive signal for machine learning and deep learning models.

## Dataset
- Source: Binance public Spot API
- Endpoint used in notebook: `/api/v3/klines`
- Symbol: BTCUSDT
- Interval: 1h
- Date range: configurable in the notebook

The dataset is external/open-source market data and does not come from sklearn or keras.

## Methods
Traditional machine learning:
- Majority-class baseline
- Logistic Regression
- Support Vector Machine
- Random Forest
- Gradient Boosting

Deep learning:
- TensorFlow Sequential dense neural network
- TensorFlow Functional API neural network
- TensorFlow LSTM sequence model
- tf.data input pipeline

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrix
- ROC curve
- Learning curves

## Reproducibility
The notebook:
- Sets random seeds
- Downloads and caches raw data
- Uses time-based train/validation/test split
- Saves experiment results to CSV
- Saves trained models and scaler artifacts

## How to Run
1. Open `crypto_price_direction_ml_dl.ipynb` in Google Colab or Jupyter.
2. Run the install cell if needed.
3. Run all notebook cells top-to-bottom.
4. Review the generated charts and experiment table.
5. Push notebook and outputs to GitHub for grading.

## Warning
This project is for education and research. It is not a production trading bot and should not be used as financial advice.