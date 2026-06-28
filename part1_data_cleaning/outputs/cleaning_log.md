# Data Cleaning Log

## Project Overview

This project involved cleaning and validating retail order data according to defined business rules.

## Cleaning Activities Performed

### Text Standardization

* Standardized customer_name
* Standardized segment
* Standardized category
* Standardized sub_category
* Standardized region
* Standardized ship_mode

### Date Cleaning

* Standardized mixed date formats
* Created order_date_clean
* Created ship_date_clean
* Corrected date parsing issues

### Duplicate Handling

* Removed 20 exact duplicate records
* Flagged approximately 25 duplicate order IDs with conflicting information

### Missing Value Treatment

* Filled 25 missing region values with "Unknown"
* Filled 21 missing ship_mode values with "Unknown"

### Validation Rules Applied

* Discount validation (0 to 0.5)
* Shipping date validation
* Duplicate order ID validation

### Calculated Fields Created

* shipping_delay_days
* cleaned_discount
* calculated_sales
* calculated_profit
* profit_margin

## Final Outcome

The dataset was cleaned, validated, and prepared for reporting and analysis.
