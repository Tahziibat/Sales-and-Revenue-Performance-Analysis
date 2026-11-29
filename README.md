# Sales and Revenue Performance Analysis

### Project Overview

This project focuses on analyzing the performance of a Nigerian retail business to understand its sales performance and overall business growth.
	
The analysis aims to provide business insights that help decision-makers identify revenue drivers, evaluate product and category performance, and uncover areas of improvement across the business.

### Data Description 

The dataset contains 6,000 transactional records from physical stores and online channels across multiple branches, covering the period from 2024 to 2026.

It spans five product categories: Beauty and Personal care, Electronics, Fashion, Food and Beverage, and Home and Living. 

The dataset also captures customer demographics, product details, pricing, discounts, and order status across transaction.

Following data cleaning, the dataset contains 5,887 valid records. Of these 4,572 are Completed orders, while the remaining records are classified as Cancelled, Pending, or Returned.

All analysis in this report is based on Completed orders only, since these only represent confirmed sales.

### Tools

Microsoft Excel

It was used for data cleaning, filtering, data transformation, and analysis. Excel formulas were used to clean and validate the data, create calculated columns, and derive key metrics. Pivot tables was used to analyze, while the final insights were presented through an interactive dashboard. 

### Data Cleaning & Preparation 

General Data Cleaning 

Handling missing values:  Missing values were identified and investigated to determine whether the information could be recovered from other columns before deciding whether to remove the records.

Removing duplicate records: Duplicate order IDs were checked and removed to prevent the same records multiple times.

Standardizing inconsistent formats: Inconsistent format across date and other variables were standardized to ensure consistency and accurate analysis.

```sql
SELECT * FROM table 1
WHERE cond = 2;
```













