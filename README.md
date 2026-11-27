# Global Layoffs Data Cleaning and Analysis

This MySQL project turns a raw company layoffs dataset into a cleaned table, then uses SQL to explore how reported layoffs vary by company, industry, country, and time.

## Project files

| File | Contents |
| --- | --- |
| [Cleaning SQL](./data_cleaning_layoffs_project.sql) | Staging, deduplication, standardization, date conversion, and missing-value handling. |
| [Exploratory SQL](./exploratory_data_analysis%20world_layoffs%20project.sql) | Aggregations, rolling monthly totals, and company rankings by year. |
| [Raw dataset](./layoffs.csv) | Original records used in the cleaning workflow. |
| [Cleaned dataset](./layoffs_cleaned_data.csv) | Export of the cleaned data for inspection. |

## What the cleaning script does

1. Copies the raw data into staging tables so the original table stays intact.
2. Uses `ROW_NUMBER()` to identify duplicate records and removes them from the second staging table.
3. Trims company names, standardizes industry and country values, and converts text dates to SQL dates with `STR_TO_DATE()`.
4. Fills missing industries when another record from the same company supplies a value. Removes rows where both layoff measures are missing, then drops the temporary row-number column.

## What the analysis covers

- Reported layoffs by company, industry, country, year, and funding stage.
- Monthly and cumulative totals using a common table expression and a window function.
- Companies ranked by reported layoffs within each year using `DENSE_RANK()`.

## Run order in MySQL

Import the raw CSV as `layoffs` in a fresh MySQL 8 schema. Keep the original date field as text so the cleaning script can convert it. Follow the cleaning script’s `layoffs_staging2` path for deduplication and skip the earlier exploratory `DELETE FROM duplicate_cte` statement. Then run the exploratory script against `layoffs_staging2`.
