# Cleaning Log — Retail Order Data

## 1. Issues Found in Raw Data (`raw_orders.xlsx`)

| Area | Issue |
|---|---|
| Text fields | Inconsistent casing (`EAST`, `East`, `east`), leading/trailing spaces, double-spaces inside values (`Standard  Class`, `Small  Business`, `Office  Supplies`), inconsistent customer name spacing |
| Dates | `order_date` and `ship_date` mixed at least 4 formats in the same column: `21 Jul 2024`, `07/27/2024`, `2024-05-24`, `28-11-2024` |
| Duplicates | 20 exact duplicate rows (every column identical). 31 `order_id` values repeated; of those, 12 had conflicting field values across the repeated rows |
| Missing values | `region` missing in 25 rows, `ship_mode` missing in 21 rows, `discount` missing in 18 rows |
| Discount | Stored inconsistently as decimal (`0.2`), integer (`0`), and percent-string (`'70%'`, `'85%'`). Negative values present (e.g. `-0.19`). Some values exceeded an 80% reasonable cap |
| Sales/Profit | 45 rows where `quantity × unit_price × (1−discount)` did not match the reported `sales` value by more than ₹1, and the same 45 rows mismatched on `profit` |
| Shipping | 21 rows had `ship_date` earlier than `order_date` |
| Status fields | `order_status` and `payment_status` had the same casing/spacing inconsistencies as other text fields |

## 2. Cleaning Actions Performed

1. **Text fields** — collapsed repeated whitespace, trimmed leading/trailing spaces, and applied consistent Title Case to `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`, `customer_name`.
2. **Dates** — parsed `order_date` / `ship_date` against the four formats observed (`%d %b %Y`, `%m/%d/%Y`, `%d-%m-%Y`, `%Y-%m-%d`) plus a fallback parser, then wrote all dates back in a single ISO (`YYYY-MM-DD`) format. Rows that didn't match any known format were flagged `order_date_invalid` / `ship_date_invalid` rather than guessed.
3. **Duplicates** — removed the 20 exact duplicate rows (kept first occurrence). The 12 `order_id` groups with conflicting data were **not deleted**; all of their rows remain in `cleaned_orders.xlsx` flagged `is_conflicting_duplicate = TRUE` for manual review (24 rows total).
4. **Discount** — parsed percent-strings (`'70%'` → `0.70`) and numeric values into a single `cleaned_discount` decimal field. Negative values and values over 80% were flagged `discount_invalid` and excluded from sales/profit calculations (left blank rather than guessed).
5. **Missing region / ship_mode** — filled with `"Unknown"` and flagged (`region_missing`, `ship_mode_missing` = TRUE) per the business rule.
6. **Missing discount** — filled with `0` only where `quantity` and `unit_price` were both present and valid; otherwise left missing and flagged.
7. **Calculated columns** added: `cleaned_discount`, `calculated_sales`, `calculated_profit`, `profit_margin`, `shipping_delay_days`, `order_month`, `order_year`, `data_quality_flag` — all delivered as live Excel formulas in `cleaned_orders.xlsx`, not hardcoded values.

## 3. Business Rules Applied

| Rule | Action Taken |
|---|---|
| Missing region | Filled `Unknown`, flagged |
| Missing ship_mode | Filled `Unknown`, flagged |
| Missing discount | Set to 0 only if quantity & unit price valid; otherwise left blank and flagged |
| Negative discount | Flagged invalid, excluded from sales/profit calculation |
| Discount > 80% | Flagged invalid, excluded from sales/profit calculation |
| Cancelled orders | Excluded from completed sales summary (`contributes_to_completed_sales = FALSE`) |
| Failed payments | Excluded from completed sales summary |
| Refunded orders | Summarized separately in pivot report ("Refund-Cancel-Fail by Region" sheet); not counted in completed sales |
| Ship date before order date | Flagged `ship_before_order_flag`, classified as `data_quality_flag = Invalid` |

## 4. Assumptions Made

- Where a slash-formatted date (`MM/DD/YYYY`) was ambiguous, month-first (US-style) interpretation was used consistently, matching the unambiguous examples observed in the same column (e.g. `08/31/2024` can only be month/day).
- A discount above **80%** was treated as outside a reasonable business range and flagged invalid; this threshold is an assumption since the assignment did not specify an exact ceiling.
- A sales or profit mismatch was only flagged if the difference exceeded **₹1** (to absorb floating-point rounding, not a real error).
- "Completed sales summary" was interpreted as orders with `order_status = Completed` **and** `payment_status = Paid`; an order cancelled or with failed payment does not count even if marked completed in one field.

## 5. Records Removed

- **20 rows** removed — exact full-row duplicates (kept first occurrence only).

## 6. Records Flagged (not removed)

- **24 rows** — belong to `order_id` groups with conflicting duplicate data; kept for manual review.
- **25 rows** — missing region (filled `Unknown`).
- **21 rows** — missing ship_mode (filled `Unknown`).
- **18 rows** — missing discount.
- **19 rows** — invalid discount (negative or >80%).
- **21 rows** — ship date earlier than order date.
- **45 rows** — sales calculation mismatch.
- **45 rows** — profit calculation mismatch.
- Overall: **760 Clean**, **50 Warning**, **102 Invalid** out of 912 rows remaining after dedup.

## 7. Limitations of This Cleaning Process

- Conflicting duplicate `order_id` records were flagged, not resolved — a real analyst would need source-system context to determine which version is correct.
- Date parsing relies on a fixed list of observed formats; any date format not seen in this dataset sample would fall back to a generic parser and could still be misclassified.
- The 80% discount ceiling and ₹1 mismatch tolerance are reasonable assumptions, not values stated in the original business requirements.
- `calculated_sales` / `calculated_profit` are left blank for rows with an invalid discount, since computing them would require guessing what the "true" discount should have been.
