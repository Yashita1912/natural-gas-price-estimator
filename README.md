# natural-gas-price-estimator

## Overview

This project forecasts natural gas prices using historical monthly price data and the Holt-Winters Exponential Smoothing model. It estimates gas prices for any given date within the historical dataset (interpolation) and forecasts prices up to one year beyond the available data (extrapolation).

The project was developed as part of the JPMorgan Chase & Co. Quantitative Research Virtual Experience Program.

---

## Objective

The aim of this project is to build a pricing tool that can estimate natural gas purchase prices for any specified date. Such estimates can support commodity traders when valuing long-term natural gas storage contracts.

---

## Dataset

- Historical monthly natural gas prices
- Time period: **31 October 2020 – 30 September 2024**
- Frequency: Monthly observations

---

## Methodology

The project follows these steps:

1. Load and clean the historical price data.
2. Perform exploratory data analysis to identify trends and seasonal patterns.
3. Fit a Holt-Winters Exponential Smoothing model.
4. Forecast natural gas prices for one additional year.
5. Create an interactive function that accepts a date as input and returns the estimated gas price.

---

## Features

- Historical price interpolation
- One-year price forecasting
- Interactive user input
- Seasonal trend modelling using Holt-Winters
- Data visualization of historical and forecasted prices

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels (Holt-Winters Exponential Smoothing)

---

## Example

**Input**

```
Enter a date (YYYY-MM-DD):
2025-06-15
```

**Output**

```
Estimated Natural Gas Price: $3.18 per MMBtu
```

---

## Repository Structure

```
Natural-Gas-Price-Estimator/
│
├── Natural_Gas_Price_Estimator.ipynb
├── Natural_Gas_Prices.csv
├── README.md
```

---

## Future Improvements

- Compare Holt-Winters with ARIMA and Prophet models.
- Incorporate weather and macroeconomic indicators.
- Develop an interactive web dashboard using Streamlit.
- Evaluate model accuracy using forecasting error metrics.

---

## Author

Developed by **Yashita Awasthi** as part of the JPMorgan Chase & Co. Quantitative Research Virtual Experience Program.
