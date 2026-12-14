# Steps in Power Query (Excel: Data > Get Data, or Power BI: Transform Data)

Put the `data` folder at `C:\PowerQuery\data` (or change the path in the M code).

## A. Clean one file (Sales_North), with the buttons
1. **Get Data > From Text/CSV** > `sales_north.csv` > **Transform Data**.
2. **Remove Rows > Remove Top Rows** > 2.
3. **Use First Row as Headers**.
4. Select `Region` > **Replace Values**: replace empty with `null`. Then **Transform > Fill > Down**.
5. Select `Product` > **Transform > Format > Trim**, then **Format > Capitalize Each Word**.
6. Select `Amount` > **Replace Values**: `Rs` with nothing, then `,` with nothing. Change type to **Decimal Number**.
7. `Order Date` > **Change Type > Using Locale** > Date, English (United Kingdom) (the dates are day-month-year).
8. `Qty` > **Whole Number**.
9. Select all columns > **Remove Rows > Remove Duplicates**.
10. Rename the query `Sales_North`. Look at the **Applied Steps** panel: this is your recorded recipe.

## B. Repeat for Sales_South
Right click `Sales_North` in the Queries pane > **Duplicate**, then change the file in the Source step. Rename it `Sales_South`.

## C. Load Products, then Append and Merge
1. Load `products.csv` as `Products` (promote headers).
2. **Home > Append Queries as New** > `Sales_North` + `Sales_South` > name it `Sales_All`.
3. **Home > Merge Queries** on `Sales_All` and `Products`, matching `Product`, join kind **Left Outer**. Expand the new column and keep only `Category`.

## D. Unpivot the targets
Load `targets_wide.csv`, select `Region`, then **Transform > Unpivot Other Columns**. Rename the columns `Month` and `Target`.

## E. Refresh test (this is the whole point)
Add a new row to `sales_north.csv`, then click **Refresh**. The same steps run again by themselves.

## Check your result
Compare `Sales_All` with `data/expected_sales_clean.csv`.

| Check | Expected |
|---|---|
| Rows in Sales_All | 24 (12 North + 12 South) |
| Duplicates removed | 2 per file |
| Sum of Amount | 53,350 |
| North / South Amount | 21,330 / 32,020 |
| By Category | Accessories 17,000, Electronics 35,100, Stationery 1,250 |
| Targets_Long | 6 rows (2 regions x 3 months) |

Take your screenshots (Win + Shift + S): raw data before, Applied Steps panel, the Merge dialog, the Unpivot result, and the final Sales_All table.

The `m-code/` folder has the same steps as M code: open **Advanced Editor** in a query and compare.
