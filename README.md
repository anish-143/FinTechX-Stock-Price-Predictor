# FinTechX Stock Price Predictor

A Django-based stock and index prediction dashboard built with Plotly, yfinance, and machine learning.

## Features

- Home dashboard with top Indian indices, market heatmap, gainers/losers, and quick pick tickers
- Stock prediction page with intraday candlestick chart, regression models, and next-day price forecast
- Index direction classification with multiple models and ensemble predictions
- Fundamental data summary for ticker symbols
- Autocomplete search supported via JSON ticker list

## Requirements

- Python 3.14+
- Django
- pandas
- numpy
- scikit-learn
- xgboost
- yfinance
- plotly
- ta

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/anish-143/FinTechX-Stock-Price-Predictor.git
   cd FinTechX-Stock-Price-Predictor
   ```

2. Install dependencies:
   ```bash
   c:/python314/python.exe -m pip install -r requirements.txt
   ```

3. Run Django migrations:
   ```bash
   c:/python314/python.exe manage.py migrate
   ```

4. Start the development server:
   ```bash
   c:/python314/python.exe manage.py runserver
   ```

5. Open the app in your browser:
   ```text
   http://127.0.0.1:8000/
   ```

## Notes

- The project uses SQLite (`db.sqlite3`) for local development.
- Predicted feature and test CSV files are saved under `media/training/` when a ticker is predicted.
- If the app cannot fetch data from Yahoo Finance, the result page will show an informative error message.

## Existing GitHub remote

This repository is already linked to:

```
https://github.com/anish-143/FinTechX-Stock-Price-Predictor.git
```
