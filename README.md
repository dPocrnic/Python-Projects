#Apple Quarterly Revenue Forecasting

A time-series regression project that forecasts Apple Inc. (AAPL) quarterly revenue using ordinary least squares (OLS), seasonal dummy variables, and interaction terms. Built for AFM 244 (Predictive Analytics) at the University of Waterloo.

Overview

The notebook walks through a full forecasting workflow on ~20 years of Apple quarterly sales data (fiscal Q2 2001 – fiscal Q1 2024):

Load and filter quarterly Compustat sales data down to Apple.
Visualize the revenue trend over time.
Engineer a time index and seasonal/holiday dummy variables.
Fit and compare three regression models on a train/test split.
Select the best model by test-set MAPE.
Refit on all data and forecast the next four quarters with an 80% prediction interval.
Models compared
Model	Specification	Purpose
1 – Trend only	revenue = β0 + β1·time	Baseline linear time trend
2 – Release dummy	+ release_dummy + (time × release_dummy)	Adds the holiday (fiscal Q1) effect
3 – Full seasonal	+ q1 + q2 + q3 + (time × q1)	Captures all quarterly seasonality (Q4 = reference)

The models are trained on the first 75% of quarters and tested on the most recent 25%, then scored with mean absolute percentage error (MAPE). Model 3 is selected: per the notebook, it cuts test MAPE from roughly 16% (trend only) to roughly 12%. (These figures are printed by the notebook when run — verify against your own output.) A log-linear variant was also tried but performed worse out-of-sample because Apple's growth flattened after ~2018, so the linear specification was kept.

Repository contents
File	Description
AFM244_S26_Week11_Thursday.ipynb	Main analysis notebook
qSales_2024.csv	Quarterly sales data (Compustat: gvkey, tic, datadate, saleq, etc.) — required input, not included
synthetic_data.csv	Pre-built future time/dummy rows for out-of-sample prediction — required input, not included

Note: the input CSVs are course-provided data and are not committed to this repo. Place them in the same directory as the notebook before running.

Requirements
Python 3.9+
pandas
numpy
statsmodels
matplotlib

Install with:

bash
pip install pandas numpy statsmodels matplotlib
How to run
Clone the repository and add qSales_2024.csv and synthetic_data.csv to the project folder.
Open the notebook:
bash
   jupyter notebook AFM244_S26_Week11_Thursday.ipynb
Run the cells top to bottom. The final cell plots historical revenue alongside the four-quarter forecast and its 80% prediction interval.
Method notes
datadate is parsed to a datetime so the series is treated as ordered time.
time is a simple 1…N period counter used as the independent variable (standard time-series regression setup).
Prediction intervals use obs_ci_lower / obs_ci_upper (individual-observation intervals), not the narrower mean-confidence intervals.
Q4 is the omitted reference category; each quarter dummy is interpreted relative to Q4.
Author

David Pocrnic — University of Waterloo, Accounting & Financial Management

Disclaimer

Coursework project for educational purposes. Forecasts are illustrative and not investment advice.
