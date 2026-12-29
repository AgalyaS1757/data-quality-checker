# Data Quality Checker

Finds common data problems in a table, explains them using an LLM and exports a flagged file.

# Expense Tracker

Reads receipt images with OCR, extracts details using an LLM and charts monthly spending.

## Features
- Reads JPG and PNG receipts
- Extracts shop, date and total
- Flags incomplete results for manual checking
- Saves expenses to a CSV
- Shows a monthly spending chart

## Tech
Python, Tesseract OCR, Pandas, Matplotlib, Google Colab AI

## How to run
1. Open `expense_tracker.ipynb` in Google Colab
2. Run the cells in order
3. Upload receipt images
4. Check the results against the receipts

## Limitations
- OCR and the LLM can make mistakes
- Receipts with the same shop, date and total are merged
- Receipt text is sent to an AI model
- The CSV is lost when the Colab runtime is deleted, so download it
