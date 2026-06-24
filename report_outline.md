# Written Report Outline

## Title
Predicting Cryptocurrency Price Direction Using Traditional Machine Learning and Deep Learning

## Abstract
Briefly summarize the problem, dataset, models, experiments, main results, and limitations.

## 1. Introduction
- Explain the crypto price-direction problem.
- Explain why short-term prediction matters.
- State that the project compares traditional ML and deep learning.
- Define the target variable: next candle up/down.

## 2. Literature Review
Include at least 10 scholarly sources. Focus on:
- Financial time-series prediction
- Machine learning in cryptocurrency markets
- Technical indicators and their limitations
- Neural networks/LSTM for financial forecasting
- Evaluation methods for classification

## 3. Methodology
### 3.1 Dataset
- Binance BTC/USDT OHLCV data
- Time interval and date range
- Data fields

### 3.2 Preprocessing
- Missing values
- Duplicate timestamps
- Feature scaling
- Time-based train/validation/test split

### 3.3 Feature Engineering
- Returns
- Candle range and wick features
- RSI
- MACD
- Moving averages
- Volatility
- Bollinger Bands
- Volume features

### 3.4 Models
- Baseline
- Logistic Regression
- SVM
- Random Forest
- Gradient Boosting
- TensorFlow Sequential model
- TensorFlow Functional model
- LSTM sequence model

## 4. Experiments and Results
Include an experiment table with:
- Experiment ID
- Model
- Hyperparameters
- Dataset split
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Observation

## 5. Error Analysis
Discuss:
- Confusion matrix
- False positives
- False negatives
- ROC curve
- Learning curves
- Overfitting/underfitting
- Bias-variance tradeoff

## 6. Discussion
Critically explain:
- Which model performed best
- Whether the best model actually beats baseline meaningfully
- Whether results are strong enough for trading use
- Dataset limitations
- Why direction prediction is not the same as profitable trading

## 7. Conclusion
Summarize findings and future improvements.

## References
Use IEEE style.