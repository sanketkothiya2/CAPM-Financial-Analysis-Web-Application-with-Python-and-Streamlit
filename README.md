# CAPM Financial Analysis Web Application

This project is a Streamlit web application for analyzing stocks with the Capital Asset Pricing Model (CAPM). It lets you compare selected stocks against the S&P 500 benchmark, visualize price movement, calculate beta, and estimate expected return.

## Project Summary

The app was built with Python and focuses on financial data analysis and interactive visualization. It uses historical stock prices and market data to help users understand risk and return relationships.

Key ideas covered in the project:

- CAPM-based expected return calculation
- Beta estimation against the S&P 500
- Interactive charts for stock price comparison
- Normalized price visualization for easier comparison
- Streamlit-based user interface for quick analysis

## Tech Stack

- Python
- Streamlit
- Pandas
- NumPy
- Plotly
- yfinance
- pandas_datareader

## Folder Structure

```text
CAPM/
  capm_functions.py
  CAPM_Return.py
  pages/
    Calculate_Beta.py
```

## Main Files

- CAPM/capm_functions.py contains the reusable helper functions for plotting, normalizing data, calculating daily returns, and computing beta.
- CAPM/CAPM_Return.py is the main Streamlit app for analyzing one stock at a time.
- CAPM/pages/Calculate_Beta.py is an additional Streamlit page that compares multiple stocks.

## What the App Does

- Lets the user choose stocks and analysis period.
- Downloads historical stock data and S&P 500 data.
- Merges market and stock datasets on date.
- Shows data tables for the merged dataset.
- Displays interactive price charts.
- Calculates beta and CAPM return values.

## How to Run

1. Install the required Python packages.
2. Open a terminal in the project root.
3. Run the main app with Streamlit.

Example:

```bash
streamlit run CAPM/CAPM_Return.py
```

If you want to use the other page directly, Streamlit will also load the pages folder automatically when running the main app.

## Notes

- The project uses the S&P 500 as the market benchmark.
- The CAPM calculation in the current code assumes a zero risk-free rate.
- Make sure the data sources are reachable when running the app.
