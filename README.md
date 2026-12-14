# Power Query cleaning

## What I did
Cleaned messy sales files in Power Query: removed junk top rows, promoted headers, filled down blank regions, fixed product names (trim and capitalise), turned "Rs 1,200" text into numbers, changed date and number types, and removed duplicates. Then I appended the North and South files, merged the product categories, and unpivoted a wide targets table. I tested Refresh with a new row.

## Files
- `data/` raw files (sample), plus `expected_sales_clean.csv` to check my result
- `m-code/` the M code of each query
- `build-steps.md` my steps and the numbers to check
- `screenshots/` my screenshots (raw data, applied steps, merge, unpivot, final table)
- my Excel or Power BI file with the queries

## Choices I made
(explain in your own words: why fill down, why clean before append, why left outer merge, why unpivot the targets)

## One thing I would do differently
(write one thing in your own words)
