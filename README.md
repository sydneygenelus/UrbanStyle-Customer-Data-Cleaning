# 🧹 UrbanStyle Customer Data Cleaning & Analysis

A Python project using **Pandas** to clean, standardize, and analyze messy customer data for UrbanStyle. This project focuses on real-world data issues such as missing values, inconsistent formats, and duplicates.

---

## 📌 Overview

This project simulates a **customer dataset with common data quality problems** and walks through the full data cleaning pipeline:

* Data loading & inspection
* Missing value handling
* Data type corrections
* Text standardization
* Duplicate removal
* Feature engineering
* Insight generation

---

## 🚀 Features

### 🔍 Data Exploration

* Load dataset into a Pandas DataFrame
* Inspect structure, data types, and preview records
* Identify missing values and duplicates

### ⚠️ Data Cleaning

* Handle missing values:

  * Median imputation (e.g., satisfaction rating)
  * Forward-fill for dates
  * Default values for categorical fields
* Remove duplicate customer records
* Fix inconsistent formats (dates, currency, numbers)

### 🔧 Data Transformation

* Convert:

  * Dates → `datetime`
  * Currency → numeric
  * Numeric fields → proper types
* Standardize:

  * Names (proper case)
  * Categories (consistent capitalization)
  * Phone numbers → `(XXX) XXX-XXXX`

### ➕ Feature Engineering

* `days_since_last_purchase`
* `average_purchase_value`
* `purchase_frequency_category`:

  * High (≥ 10 purchases)
  * Medium (5–9 purchases)
  * Low (< 5 purchases)

### 📊 Data Analysis

* Average spending by loyalty status
* Revenue by product category
* Correlation between satisfaction and spending

### 🧾 Reporting

* Data quality summary
* Standardization summary
* Key business insights
* Clean dataset preview

---

## 🧠 Key Concepts Used

* Pandas Data Cleaning Techniques
* Handling Missing Data
* Data Type Conversion
* String Manipulation
* Feature Engineering
* GroupBy & Aggregations
* Correlation Analysis

---

## 📂 Project Structure

```id="p9x2k1"
module10-assignment.py   # Main data cleaning & analysis script
README.md                # Project documentation
```

---

## ▶️ How to Run

1. Ensure Python 3 is installed
2. Install required libraries:

   ```bash
   pip install pandas numpy
   ```
3. Run the script:

   ```bash
   python module10-assignment.py
   ```

---

## 🧪 Dataset Details

The dataset includes customer information such as:

| Column                 | Description               |
| ---------------------- | ------------------------- |
| customer_id            | Unique customer ID        |
| first_name / last_name | Customer name             |
| email                  | Email address             |
| phone                  | Phone number              |
| join_date              | Account creation date     |
| last_purchase          | Most recent purchase      |
| total_purchases        | Number of purchases       |
| total_spent            | Total amount spent        |
| preferred_category     | Favorite product category |
| satisfaction_rating    | Customer rating           |
| age                    | Customer age              |
| city / state           | Location                  |
| loyalty_status         | Membership tier           |

> ⚠️ The dataset is intentionally messy and simulated within the script using `StringIO`.

---

## 🧹 Data Issues Addressed

* Missing values across multiple columns
* Duplicate customer records
* Inconsistent date formats
* Currency formatting issues (`$`, commas)
* Mixed casing in text fields
* Irregular phone number formats

---

## 📊 Key Outputs

* 📌 Cleaned, analysis-ready dataset
* 💰 Revenue insights by category and loyalty status
* 📈 Customer behavior metrics
* 🔗 Correlation between satisfaction and spending

---

## 📈 Example Insights

* Customer spending varies significantly by **loyalty tier**
* Certain categories generate higher revenue
* Purchase frequency helps segment customers effectively
* Data cleaning significantly improves analysis reliability

---

## 🔧 Key Variables

| Variable                  | Description                           |
| ------------------------- | ------------------------------------- |
| `raw_df`                  | Original dataset                      |
| `df_no_missing`           | Dataset after handling missing values |
| `df_typed`                | Data with corrected types             |
| `df_text_cleaned`         | Standardized text fields              |
| `df_no_duplicates`        | Deduplicated dataset                  |
| `df_final`                | Final cleaned dataset                 |
| `avg_spent_by_loyalty`    | Avg spend by loyalty tier             |
| `category_revenue`        | Revenue by category                   |
| `satisfaction_spend_corr` | Correlation metric                    |

---

## 💡 Business Insights

* High-frequency customers contribute significantly to revenue
* Loyalty programs influence spending behavior
* Certain product categories dominate revenue generation
* Clean data enables more accurate strategic decisions

---

## 🔮 Future Improvements

* Add visualizations (Matplotlib / Seaborn)
* Export cleaned dataset to CSV
* Build a dashboard (Streamlit)
* Integrate real-world datasets
* Automate cleaning pipelines

---

## 🎓 Purpose

This project is part of a learning module on:

> **Data Manipulation and Cleaning with Pandas**

---

## 📄 License

This project is for educational purposes only.

---
