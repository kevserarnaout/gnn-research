> **Status:** ✅ Completed 
**Notebook:** `notebooks/01_transaction_time_series.ipynb` 
> **Last Updated:** July 2026

# 03 - Time Series Construction and Visualization

## Objective

The objective of this stage was to transform the raw event-based insider transaction records into a structured daily time series and visualize transaction activity over time.

This transformation enables temporal analysis and provides the foundation for extracting time-series features in later stages of the research.

---

## Why Time Series?

The original dataset contains individual insider transactions.

However, many financial analyses require observations to be organized chronologically.

Instead of analyzing thousands of independent transaction records, the data was aggregated by transaction date to produce a daily time series.

This representation makes it possible to study temporal patterns, detect unusual periods of activity, and apply time-series analysis techniques.

---

## Data Preparation

The `transaction_date` column was converted from a text string into the datetime format.

This conversion allows Python to recognize dates correctly and perform chronological operations such as grouping and sorting.

After the conversion, the dataset was grouped by transaction date.

The number of insider transactions occurring on each day was then calculated.

The resulting time series contains:

- Date
- Daily transaction count

---

## Visualization

A line chart was created to visualize the daily number of insider transactions over time.

The visualization provides an overview of how insider trading activity changes throughout the observation period.

---

## Statistical Summary

The constructed daily time series contains:

- 803 daily observations
- Mean daily transactions: **8.82**
- Median daily transactions: **3**
- Minimum: **1**
- Maximum: **271**
- Standard deviation: **24.39**

These statistics indicate that transaction activity is highly variable across time.

---

## Observations

The visualization revealed several important characteristics of the data.

- Large spikes appear mainly between approximately 2004 and 2008.
- After 2009, transaction activity becomes relatively stable with occasional spikes.
- Most days contain only a small number of insider transactions.
- The time series exhibits considerable short-term fluctuations.

---

## Interpretation

The difference between the mean and median suggests that a relatively small number of days contain unusually high transaction activity.

The raw time series appears noisy, making it difficult to identify long-term patterns directly from the original data.

These observations suggest that smoothing techniques, such as Moving Average, may help reveal underlying trends.

---

## Figure

**Figure 1. Daily Insider Transactions**

Image: `figures/01_daily_insider_transactions.png`

This figure shows the daily number of insider transactions after aggregating individual transaction records by date. The visualization reveals periods of unusually high transaction activity as well as quieter periods over the observation window.
---

## Key Takeaways

This stage transformed raw transaction records into a structured daily time series suitable for temporal analysis.

The first visualization provided valuable insight into the temporal behavior of insider transaction activity and motivated the use of smoothing methods in the next stage.

---

## Next Step

Apply Moving Average to smooth short-term fluctuations and better understand long-term trends in insider transaction activity.