# World Layoffs Data Cleaning Project using SQL

## Project Overview
The objective of this project is to clean and transform a raw dataset of layoffs to make it ready for exploratory data analysis (EDA). Using MySQL, I performed various data cleaning techniques to ensure data integrity, handle inconsistencies, and optimize the dataset for further analysis.

## Tools & Technologies Used
- **Database:** MySQL
- **Tool:** MySQL Workbench
- **Language:** SQL

##  Data Cleaning Steps
To ensure the dataset is reliable, I followed these key steps:
1. **Creating a Staging Environment:** I created a `layoffs_staging` table to perform all cleaning operations, ensuring the original raw data remains untouched as a backup.
2. **Removing Duplicates:** Using the `ROW_NUMBER()` window function partitioned by key columns, I identified and removed duplicate records.
3. **Standardizing Data:**
   - Trimmed unwanted spaces from strings.
   - Standardized industry names (e.g., merging different variations of 'Crypto' into one standard name).
   - Fixed naming inconsistencies in the country column.
5. **Time-Series Formatting:** Converted the `date` column from a text format to a proper SQL `DATE` format using the `STR_TO_DATE` function to enable time-based analysis.
6. **Handling Null and Empty Values:**
   - Populated missing industry values based on other records from the same company.
   - Removed rows where both `total_laid_off` and `percentage_laid_off` were NULL, as they were not useful for analysis.
9. **Final Cleanup:** Dropped temporary columns (like `row_num`) used during the cleaning process to keep the final table clean.

## Repository Structure
- `data_cleaning_layoffs_project.sql`: The complete SQL script containing all the queries used for cleaning.
- `layoffs.csv`: The original raw dataset.
- `layoffs_cleaned_data.csv`: The final processed and cleaned dataset exported from SQL.

## Key Learnings
Through this project, I gained hands-on experience in managing the data cleaning lifecycle, writing complex SQL queries, and understanding the importance of data staging and integrity in the analytical process.
