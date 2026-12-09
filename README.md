# VirtualWorks Data Analytics Internship — Task 1: Data Cleaning & Structural Validation

## Project Overview
This repository contains the complete data cleaning, structural validation, and audit trail for **Task 1** using the **VirtualWorks practice dataset `retail_orders_raw.csv`** (1,251 synthetic 2025 online retail orders across 13 columns).

## Repository Contents
| File | Description |
| :--- | :--- |
| `retail_orders_raw.csv` | Original raw dataset (1,251 rows × 13 columns), kept completely unchanged for comparison. |
| `retail_orders_clean.csv` | Cleaned and validated dataset (1,196 rows × 13 columns) ready for analysis. |
| `VirtualWorks_Task1_Workbook.xlsx` | Multi-tab workbook containing `Data dictionary`, `Cleaning log`, `Validation`, `Raw data`, and `Clean data`. |
| `task1_data_cleaning.ipynb` | Executed Jupyter / Google Colab notebook containing profiling, step-by-step cleaning functions, and validation assertions. |

## Summary of Cleaning Rules Applied
1. **Exact Deduplication:** Removed 37 exact duplicate rows (1,251 → 1,214 rows).
2. **Primary Key Integrity (`order_id`):** Disambiguated 3 reused order IDs (`ORD-106083`, `ORD-106171`, `ORD-107544`) on distinct orders by appending `-A` and `-B`.
3. **Date Standardization (`order_date`):** Parsed mixed date formats (including Indian `DD/MM/YYYY` slash dates) into ISO `YYYY-MM-DD` (all within `2025-01-01` to `2025-12-31`).
4. **Text & Entity Standardization:** Normalized whitespace/casing on `customer_name`, mapped legacy/variant city names (`Bombay` → `Mumbai`, `Bangalore` → `Bengaluru`, `Madras` → `Chennai`, `Calcutta` → `Kolkata`, `Gurgaon` → `Gurugram`, etc.), standardized `category`, `payment_method`, and `delivery_status`.
5. **Missing & Impossible Value Handling:**
   - Removed 18 rows with impossible `quantity < 1` (`0`, `-1`, `-2`).
   - Imputed 22 missing `state` values via deterministic city-to-state mapping and flagged 10 unresolvable `city` blanks as `Unknown` (imputed `Chandigarh` for the 1 single-city UT record).
   - Imputed 27 missing `unit_price` values using each product's fixed catalog base price.
   - Standardized `discount` into decimal proportions (`0.00` to `0.25`), defaulting unrecorded blanks to `0.0`.
   - Nullified 16 invalid `rating` values (`0` and `6`) outside the `1–5` scale while keeping unrated orders blank.

## Validation Summary
All 9 structural validation checks passed (`0` duplicates, unique `order_id`, all dates in 2025, canonical city/category/status values, `quantity >= 1`, positive numeric `unit_price`, `0 <= discount <= 1`, `rating` in `1–5` or blank, and exact row reconciliation: `1,251 - 37 - 18 = 1,196`).
