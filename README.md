# Time Series Diagnostics and Decomposition

## Objective
I examine seasonality, stationarity, trend uncertainty, and structural changes in economic time series.

## Methodology
- I repair the retail-sales decomposition by applying robust STL to natural-log sales.
- I include a constant and linear trend in both ADF and KPSS tests of log GDP.
- I separate daily and weekly electricity-demand cycles using MSTL.
- I estimate trend uncertainty using 200 moving block bootstrap samples with eight-quarter blocks.
- I detect structural breaks in GDP growth using PELT.
- I implement regime_tests() and include it in src/decompose.py.

## Key Findings
The figures below describe the lab’s supplied expected results and need to be checked against the executed notebook.

- The ratio of the 2025 seasonal swing to the 2000 swing changes from 2.18 in dollars to 0.90 in natural logs.
- The repaired tests classify log GDP as non-stationary and GDP growth as stationary.
- MSTL estimates daily and weekly swings of 184.5 MW and 117.9 MW. Its residual standard deviation is 12.24 MW, suggesting that the seasonal components absorb some noise.
- With a penalty of 2, PELT identifies breaks after 1983 Q4 and 2000 Q1. All three regimes are classified as stationary, although their means and volatility differ.

## Running the Notebook
1. Open the notebook in Google Colab.
2. Add FRED_API_KEY to Colab Secrets and enable notebook access.
3. Run all cells in order.
4. Save the executed notebook with its charts and results.

## Files
- lab-ch20-diagnostic-completed.ipynb
- src/decompose.py
- README.md
