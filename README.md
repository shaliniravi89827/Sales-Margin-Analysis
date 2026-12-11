# SWYNEX Task 02 – Analyze Sales and Margins

## Objective
Compute net sales and gross profit by month and category, document assumptions and limitations, and provide validation evidence.

## Input
- `retail-sales-raw (1).csv` (supplied input; 525 rows, 8 columns)
- The input contains order_id, date, region, category, quantity, unit_price, unit_cost and returned.

## Tools
- Python 3
- pandas and NumPy for data preparation and calculations
- Matplotlib for charts
- openpyxl for the Excel workbook

## Method
1. Treat `order_id` as the transaction identifier and remove repeated identical IDs, retaining the first copy.
2. Parse dates. Exclude unique transactions with invalid dates; do not guess dates.
3. Exclude unique transactions with missing `unit_price`; do not invent selling prices.
4. Standardize category capitalization (e.g. `home` to `Home`).
5. Calculate gross sales before returns as quantity × unit_price.
6. Apply the stated return assumption: rows with returned=1 contribute zero net sales and zero gross profit.
7. Calculate net sales and gross profit, then aggregate by month, category, and month-category.

## Definitions
- Net sales = quantity × unit_price for non-returned transactions; returned transactions contribute zero.
- Cost of goods sold = quantity × unit_cost for non-returned transactions.
- Gross profit = net sales − cost of goods sold.
- Gross margin (%) = gross profit ÷ net sales × 100.

## Assumptions
- `returned=1` represents a full return of the transaction, not a partial return.
- `unit_cost` is the cost per unit and applies to the quantity on the transaction.
- Monetary units are not specified in the CSV; amounts are reported in source units.
- Category case differences are formatting variations, not separate categories.

## Results (source units)
- Net sales: 699,180.00
- Gross profit: 244,662.88
- Overall gross margin: 34.99%
- Unique transactions included in analysis: 483
- Returned transactions excluded from net sales/profit: 39

## Validation
See `Validation_Report.csv` and the `Validation` sheet in the workbook. Four checks are recorded with expected result, observed result, status and evidence.

## Limitations
The data does not provide taxes, shipping, discounts, partial-return amounts, overhead or inventory holding costs. Gross profit is not the same as operating profit or net profit. The return interpretation should be confirmed with the project owner if the flag has a different meaning.

## Deliverables
- `Sales_Margin_Analysis.xlsx`
- Monthly/category/month-category CSVs
- `Clean_Analysis_Data.csv`
- `Validation_Report.csv`
- PNG charts
