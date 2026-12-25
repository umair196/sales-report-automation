# Sales Report Automation

Turns three messy Excel files from different shop branches into one clean weekly sales report.

![Sales charts](sales_charts.png)

## The problem

Each branch sends its sales in a different style:

- Different column names
- Different date formats
- Prices written as text, such as `Rs 2,200`
- Repeated rows and missing quantities

Joining these files without cleaning them gives the wrong sales total.

## What it does

1. Reads the Excel file from each branch
2. Gives every file the same columns, dates, prices and product names
3. Removes repeated rows
4. Puts rows with no quantity in a separate list for a person to check, instead of guessing
5. Uses SQL to total sales by branch and product
6. Makes a weekly table, charts and a formatted Excel report

## Result

| Check | Result |
|---|---|
| Rows received | 630 |
| Repeated rows removed | 30 |
| Rows to check by hand | 12 |
| Clean rows used in the report | 588 |
| Clean rows that match the correct data | 588 of 588 |

Without removing the repeated rows, total sales would be Rs 131,310 too high.

## How to run it

1. Open [Google Colab](https://colab.research.google.com)
2. Choose **File > Upload notebook** and select `Sales_Report_Automation.ipynb`
3. Choose **Runtime > Run all**

The notebook makes its own practice files, so you don't need to add any data.

## Tools

Python, pandas, SQL (SQLite), Matplotlib and openpyxl

## Limits

- The data is made up for practice. The sales figures are not real business results.
- It knows only these three file styles. A new branch needs its own style in the `styles` table.
- Two rows count as repeated only when every value is the same.
