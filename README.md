# Retail Data Preparation Project

## Mzansi Retail Stores

**Project:** Python Data Preparation and Data Sources  
**Student:** Tebogo Melita Rakoto  
**Programme:** Data Engineering  
**Date:** 10 December 2026

---

## 1. Project Overview

This project focuses on exploring, cleaning and preparing retail data for Mzansi Retail Stores, a simulated South African retail business with branches in Johannesburg, Polokwane and Durban.

The aim is to use Python and Pandas to improve data quality, combine information from different sources and prepare a reliable dataset for business analysis.

## 2. Project Objectives

- Identify different sources of retail business data.
- Create and import datasets in CSV, JSON and Excel formats.
- Explore datasets using Python and Pandas.
- Identify and handle missing values, duplicates and invalid data.
- Correct data types and formats.
- Combine datasets from different sources.
- Calculate total sales and business performance indicators.
- Export the cleaned dataset as a CSV file.

## 3. Data Sources

The following five business data sources were identified:

1. Point of Sale (POS) – records sales transactions from physical stores.
2. Inventory Management System – tracks stock levels and products.
3. E-commerce Platform – records online purchases.
4. Customer Database – stores customer information.
5. Supplier Database – stores supplier and delivery information.

## 4. Project Datasets

The project uses three simulated datasets created using Python and Pandas.

| File | Format | Description |
|---|---|---|
| sales.csv | CSV | Contains 500 sales transactions. |
| products.json | JSON | Contains product and supplier information. |
| branches.xlsx | Excel | Contains branch names and provinces. |
| sales_clean.csv | CSV | Final cleaned and prepared dataset. |

## 5. Tools and Technologies

- Python
- Pandas
- NumPy
- Google Colab
- GitHub

## 6. Data Preparation Process

The following activities were completed:

- Imported the datasets using Pandas.
- Explored the first and last five records.
- Checked the number of rows, columns and data types.
- Checked for missing values and duplicate records.
- Practised handling missing values and duplicates using controlled errors in a copy of the dataset.
- Identified and corrected an invalid negative quantity.
- Converted the Date column into a proper date format.
- Converted Quantity into an integer.
- Combined the sales, products and branches datasets using Pandas merge().
- Created a calculated column called Total_Sales.
- Exported the final cleaned dataset as a CSV file.

## 7. Business KPIs

Five business performance indicators were calculated:

| KPI | Result |
|---|---:|
| Total Revenue | R47,118.50 |
| Total Transactions | 500 |
| Total Customers | 5 |
| Average Transaction Value | R94.24 |
| Units Sold | 1,459 |

These indicators provide an overview of sales performance, customer activity and transaction value.

## 8. Final Results

The final prepared dataset contains:

- 500 rows
- 13 columns
- 0 missing values
- 0 duplicate records

The cleaned dataset was exported successfully as `sales_clean.csv`.

## 9. Project Files

This repository contains:

- Python notebook with the project code and practical activities.
- Original sales, products and branches datasets.
- Final cleaned sales dataset.
- README documentation describing the project.

## 10. Conclusion

This project provided practical experience in using Python for data exploration, cleaning, transformation and preparation. It also demonstrated how datasets from different sources can be combined to support business analysis and decision-making.

**Note:** All retail datasets used in this project are simulated and were created for educational purposes. They do not represent actual business records.
