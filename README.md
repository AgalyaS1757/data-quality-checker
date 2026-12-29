# Data Quality Checker

Finds common data problems in a table, explains them using an LLM and exports a flagged file.

## Features
- Counts duplicate rows and missing values
- Finds invalid or negative amounts and invalid dates
- Explains the results in simple English
- Removes exact duplicates and flags other problems
- Downloads the result as a CSV

## Tech
Python, Pandas, Google Colab AI

## How to run
1. Open `data_quality_checker.ipynb` in Google Colab
2. Run the cells in order
3. Review the report and download `cleaned_data.csv`

## Limitations
- Amount and date checks need columns named `amount` and `date`
- Dates must be in YYYY-MM-DD format
- Column names and summary counts are sent to the LLM
- Check the LLM explanation against the report
