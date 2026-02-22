# IPO Predictor ML Project

Course project for the **Machine Learning** course at **Copenhagen Business School**.  
This repository contains a machine learning pipeline that predicts IPO success (1-year return vs. S&P 500 benchmark) using pre-IPO company data.

## Overview

- **Business question:** Which companies going public are successful short-term investments?
- **ML question:** Can we predict whether a company’s 1-year stock return will exceed the S&P 500 historical average (~8%) using pre-IPO features (industry, revenue, company age, etc.)?

## Project structure

- `Group4_IPO_Prediction_Project.ipynb` – main analysis and modeling notebook

## Data

The notebook is written for a CSV dataset in the format of a transaction screening report (e.g. IPO-related fields such as revenue, industry, exchange). The dataset used in the original analysis is not included in this repository (e.g. licensed data sources such as CapitalIQ). To run the notebook, place a compatible CSV file in the project root and ensure the notebook’s file path and column names match your data.

## How to run

1. Clone the repository and create a virtual environment.
2. Install dependencies: `pandas`, `scikit-learn`, `xgboost`, `fairlearn`, `matplotlib`, `seaborn`.
3. Place your data file in the project root (see **Data** above).
4. Open and run `Group4_IPO_Prediction_Project.ipynb` in Jupyter.

## License

This project is shared for reference. Use of any third-party data is subject to the terms of the respective data provider.
