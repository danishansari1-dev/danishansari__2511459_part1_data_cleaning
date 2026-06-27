# Business Data Cleaning, Validation & Excel Reporting

## 1. Problem Summary

A retail company exports order-level sales data from multiple internal systems. The export is messy — inconsistent text formatting, multiple date formats in the same column, duplicate records, missing values, invalid discounts, sales/profit calculation mismatches, and inconsistent order status values. This project cleans the dataset, validates it against a set of business rules, documents every issue and decision, and produces summary reports for business review.

## 2. Dataset Description

- **Source file:** `data/raw_orders.xlsx`
- **Rows:** 932 order records
- **Columns:** 21 — order/customer identifiers, dates, geography, product category, ship mode, quantity, unit price, discount, sales, cost, profit, payment status, order status
- **Time range:** Orders from 2024–2025

## 3. Tools Used

- **Python (pandas)** — text/date parsing, duplicate detection, business-rule logic
- **openpyxl** — building Excel workbooks with live formulas and formatting
- **LibreOffice (headless)** — recalculating formulas and rendering screenshots
- Output format: Microsoft Excel (`.xlsx`)

## 4. Cleaning Steps Performed

1. Trimmed whitespace and collapsed double-spaces in all text fields; standardized casing (`segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`, `customer_name`).
2. Parsed `order_date` and `ship_date` from four different raw formats (`21 Jul 2024`, `07/27/2024`, `2024-05-24`, `28-11-2024`) into a single consistent date format.
3. Removed 20 exact duplicate rows (kept first occurrence). Flagged — but did not delete — 24 rows belonging to 12 `order_id` groups whose duplicated rows had conflicting data.
4. Parsed `discount` out of mixed types (decimal, integer, percent-string like `'70%'`) into one numeric `cleaned_discount` field.
5. Filled missing `region` / `ship_mode` with `"Unknown"` and flagged them. Filled missing `discount` with `0` only where quantity and unit price were valid.
6. Flagged negative or >80% discounts as invalid and excluded them from sales/profit calculations rather than guessing a value.
7. Added calculated columns as **live Excel formulas**: `calculated_sales`, `calculated_profit`, `profit_margin`, `shipping_delay_days`, `order_month`, `order_year`, `data_quality_flag`.

Full details are in [`outputs/cleaning_log.md`](outputs/cleaning_log.md).

## 5. Business Rules Applied

| Rule | Action |
|---|---|
| Missing region / ship_mode | Filled "Unknown", flagged |
| Missing discount | Set to 0 only if quantity & unit price valid |
| Negative or >80% discount | Flagged invalid, excluded from calculations |
| Cancelled orders | Excluded from completed sales |
| Failed payments | Excluded from completed sales |
| Refunded orders | Summarized separately |
| Ship date before order date | Flagged invalid shipping record |

## 6. Summary of Data Quality Issues Found

| Issue | Count |
|---|---|
| Exact duplicate rows | 20 |
| Duplicate order_ids with conflicting data | 12 groups (24 rows) |
| Missing region | 25 |
| Missing ship_mode | 21 |
| Missing discount | 18 |
| Invalid discount (negative / >80%) | 19 |
| Ship date earlier than order date | 21 |
| Sales calculation mismatch | 45 |
| Profit calculation mismatch | 45 |

**Final record classification (912 rows after dedup):** 760 Clean · 50 Warning · 102 Invalid

Full breakdown in [`outputs/data_quality_report.xlsx`](outputs/data_quality_report.xlsx).

## 7. Summary of Final Pivot Reports

`outputs/pivot_summary.xlsx` contains six pivot views, two of which (Region, and Category/Sub-Category) are sorted by sales descending:

- Sales & profit by region
- Sales & profit by category and sub-category
- Order count by ship mode
- Profit margin by customer segment
- Refunded / cancelled / failed orders by region
- Monthly sales trend

## 8. Key Business Insights

- Completed & paid orders generated **₹57.5 lakh** in sales and **₹16.4 lakh** in profit, an overall margin of **~28.5%**.
- **South** is the top-performing region by sales; **Technology** is the most profitable category, led by **Copiers** as the top sub-category.
- **Corporate** customers carry the highest profit margin (~29.2%), while **Small Business** is the lowest (~27.2%).
- **34%** of all orders did not contribute to completed sales — cancelled, failed payment, or refunded — a meaningful share worth investigating with the operations team.
- Among valid shipments, average shipping delay is about **4 days**; **2.3%** of orders had a ship date recorded before the order date, indicating a data-entry or systems-integration issue worth raising with IT.

## 9. Assumptions and Limitations

- Ambiguous `MM/DD/YYYY`-style dates were read month-first, consistent with the unambiguous examples in the same column.
- An 80% discount ceiling and a ₹1 sales/profit mismatch tolerance were chosen as reasonable assumptions; neither was specified in the original requirements.
- Conflicting duplicate `order_id` records were flagged for manual review rather than resolved, since resolving them would require source-system context not available here.
- `calculated_sales` / `calculated_profit` are intentionally left blank for rows with an invalid discount rather than estimated.

Full discussion in [`outputs/cleaning_log.md`](outputs/cleaning_log.md).

## 10. Screenshots

| File | Shows |
|---|---|
| `screenshots/raw_data_preview.png` | Raw dataset before cleaning — note the four different date formats and casing inconsistencies |
| `screenshots/cleaned_data_preview.png` | Cleaned dataset with calculated columns and data quality flag |
| `screenshots/pivot_summary_1.png` | Sales & profit by region |
| `screenshots/pivot_summary_2.png` | Sales & profit by category and sub-category |

## 11. Repository Structure

```
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx
│   └── cleaned_orders.xlsx
├── outputs/
│   ├── data_quality_report.xlsx
│   ├── pivot_summary.xlsx
│   └── cleaning_log.md
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```
# danishansari__2511459_part1_data_cleaning
