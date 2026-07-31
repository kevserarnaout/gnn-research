> **Status:** ✅ Completed  
**Notebook:** `notebooks/01_transaction_time_series.ipynb`
> **Last Updated:** July 2026

# 02 - Data Exploration

## Objective

The objective of this stage was to understand the structure of the dataset before performing any preprocessing or analysis.

A thorough understanding of the data is essential for selecting appropriate preprocessing techniques and building reliable machine learning models.

---

## Dataset Overview

The project uses insider transaction data collected for companies in the S&P 500.

The dataset is stored in JSON format and contains detailed records of insider trading activities, including transaction dates, company information, executive information, transaction types, and share-related values.

Each record represents a single insider transaction.

---

## Why Data Exploration?

Before building machine learning models or financial networks, it is important to understand the characteristics of the raw data.

Data exploration helps answer questions such as:

- What information does the dataset contain?
- How is the data organized?
- Which variables are available?
- Are there missing values?
- What preprocessing steps will be required?

Understanding these properties reduces the risk of errors during later stages of the research.

---

## Loading the Dataset

The JSON dataset was loaded into Python and converted into a Pandas DataFrame.

Using a DataFrame provides a structured tabular representation of the data, making it easier to inspect, manipulate, summarize, and visualize.

---

## Initial Exploration

The dataset was explored using several Pandas functions.

The following operations were performed:

- Display the first rows of the dataset (`head()`).
- Inspect the column names (`columns`).
- Check data types and missing values (`info()`).
- Generate descriptive statistics (`describe()`).

These operations provided a general understanding of the dataset before preprocessing.

---

## Dataset Summary

The initial inspection showed that:

- The dataset contains **7,085 insider transaction records**.
- The dataset contains **8 variables**.
- No missing values were observed.
- The `transaction_date` column was stored as text and would later be converted into the datetime format.

---

## Observations

Several important observations were made during the exploration stage.

- The dataset is complete and does not contain missing values.
- Each row corresponds to a single insider transaction.
- The available variables provide sufficient information for time-series analysis.
- The transaction dates require conversion into a proper datetime format before temporal analysis can begin.

---

## Key Takeaways

This stage established a clear understanding of the dataset and its overall quality.

Exploring the data before preprocessing helped identify the necessary transformations that would be required for later stages of the project.

---

## Next Step

Convert the transaction dates into the datetime format and transform the event-based transaction records into a daily time series suitable for temporal analysis.