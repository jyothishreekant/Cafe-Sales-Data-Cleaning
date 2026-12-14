# Cafe-Sales-Data-Cleaning
A Python and Pandas project focused on cleaning a messy Cafe Sales dataset by handling missing values, checking duplicates, standardizing data, detecting outliers, and correcting data types.

# Cafe Sales Data Cleaning

## Project Overview
This project focuses on cleaning and preparing a messy Cafe Sales dataset using Python and Pandas. The main goal was to identify data quality issues and transform the dataset into a clean, analysis-ready format.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Google Colab

## Dataset
**Dataset Name:** Cafe Sales – Dirty Data for Cleaning Training

**Source:** [Kaggle Dataset]https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training

## Data Cleaning Steps
1. Loaded and explored the dataset.
2. Identified missing values and invalid entries.
3. Handled missing values using suitable methods.
4. Checked and removed duplicate records.
5. Standardised text values and formatting.
6. Detected potential outliers using the IQR method.
7. Corrected column data types.
8. Compared data quality before and after cleaning.
9. Exported the cleaned dataset as a CSV file.

## Before and After Cleaning

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Total Rows | 10,000 | 10,000 |
| Missing Values | 6,826 | 460 |
| Duplicate Rows | 0 | 0 |

The remaining 460 missing values are in the Transaction Date column. These were retained because the actual dates were unavailable.

## Project Files
- `Task_3_Data_Cleaning.ipynb` – Complete cleaning process and code.
- `cleaned_cafe_sales.csv` – Final cleaned dataset.

## Outcome
Successfully reduced missing values from 6,826 to 460 while retaining all 10,000 records. The cleaned dataset is ready for further analysis.

## Author
Jyothi Nayak
