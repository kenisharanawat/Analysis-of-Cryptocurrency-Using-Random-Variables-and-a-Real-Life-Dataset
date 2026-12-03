# Analysis of Cryptocurrency Using Random Variables and a Real-Life Dataset

Integrated Skill Project – B.Sc. (Data Science), School of Data Science, Symbiosis University of Applied Sciences, Indore (2026–2027, Semester V)

**Made by:** Kenisha Ranawat

## About the project

Bitcoin prices change every minute, which makes them a good real-world example of uncertainty. This project treats the one-minute return of BTC/USD as a **random variable**, studies its distribution, and tests whether the price five minutes ahead can be estimated better than by simply assuming "no change".

- **Data:** 7,819,438 one-minute BTC/USD records (1 Jan 2012 – 13 Nov 2026, UTC) with Timestamp, Open, High, Low, Close and Volume.
- **Statistics:** mean, variance, standard deviation, skewness, excess kurtosis and the probabilities of a price rise, fall or no change.
- **Dashboard:** interactive Power BI dashboard (year filter) with the main indicators.
- **Machine learning:** Linear Regression, Random Forest and XGBoost on 17 engineered features, evaluated with MAE, MSE, RMSE and R² on a chronological 70/15/15 split and compared with a **persistence baseline** (price stays the same).

## Key findings

- No missing values, duplicates, invalid prices, OHLC errors or timestamp gaps were found.
- One-minute returns are heavy-tailed: probability of a rise 37.92%, fall 37.60%, no change 24.48%; mean ≈ 0.
- Highest **High** is 126,272 USD (dashboard "highest price"); highest **Close** is 126,202 USD.
- Linear Regression was the best model (test MAE 56.998 USD, RMSE 87.130 USD, R² 0.9994), but it beats the persistence baseline (MAE 57.000 USD, RMSE 87.141 USD) by only about 0.002 USD, which is negligible. Random Forest and XGBoost were worse.
- XGBoost relies mostly on the current price level (Close + High + Low ≈ 87% of its importance score). This describes that model only, not cause and effect.
- The final five-minute figure is a **historical-data-based estimate**, not a forecast of the market price and not financial advice.

## Repository contents

| File | Description |
|---|---|
| `Crypto_Analysis_Project_Notebook.ipynb` | Complete executable notebook that reproduces all tables and figures |
| `Integrated_Project_Report_Crypto_Analysis_CORRECTED.docx` | Project report |
| `Crypto_Analysis_Project_CORRECTED.pptx` | Presentation |

## Dataset

Zielinski, M. (Zielak). (2026). *Bitcoin Historical Data* [Data set; file `btcusd_1-min_data.csv`]. Kaggle.
https://www.kaggle.com/datasets/mczielinski/bitcoin-historical-data

The dataset is **not** stored in this repository. The Kaggle file is updated regularly; the report uses the snapshot whose last record is 13 November 2026, 03:58 UTC, so numbers may differ slightly with a newer download.

## How to run

1. Open the notebook in Google Colab or Jupyter.
2. Provide the data in one of three ways (Section 0 of the notebook):
   - place `btcusd_1-min_data.csv` next to the notebook, or
   - let the notebook download it with `kagglehub` (needs a Kaggle account), or
   - set `DRIVE_FILE_ID` to a Google Drive copy.
3. Run all cells. With the full file, expect roughly 5–15 minutes on a free Colab CPU.
4. The last sections compare the computed values with those in the report and the dashboard.

Setting `SELF_TEST = True` runs the notebook on synthetic data only to check that the code works; those numbers are not results.

**Requirements:** Python 3, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, XGBoost, joblib (all preinstalled on Colab except possibly `kagglehub`).

## Method notes

- Return: R(t) = (P(t) − P(t−1)) / P(t−1), a fraction (multiply by 100 for %).
- Features use only past information; the target is the Close five minutes ahead.
- Chronological split with 5-row gaps; the scaler is fitted on training data only; random seed 42.
- Modelling uses the most recent 500,030 minutes (about 11½ months).

## Limitations

- The 11 April 2013 spike (−46.05% then +85.32% in consecutive minutes) was not verified against another source; it was kept and flagged.
- No statistical test was run on the difference between Linear Regression and the baseline.
- The models predict only five minutes ahead and are not suitable for trading decisions.

## License and attribution

Code and documents are for academic use. The dataset belongs to its author and is subject to the terms on its Kaggle page.
