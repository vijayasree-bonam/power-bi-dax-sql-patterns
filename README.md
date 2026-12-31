# Power BI DAX & SQL Patterns

This is my personal learning notebook of reusable DAX and SQL patterns that I commonly use while building Power BI reports. It collects generic examples for time intelligence, running totals, ranking, CTEs and window functions — no client data and no company code.

## How I use this notebook

These are patterns I revise for interviews and reuse in dashboard work. I update this notebook as I learn, adding a short "when to use" note with each pattern so I can quickly find the right approach when building or validating a report.

## DAX patterns

### 1. Year-to-date sales (TOTALYTD)

**When to use:** Show cumulative sales from the start of the year up to the selected date.

```dax
Sales YTD =
TOTALYTD (
    [Total Sales],
    'Date'[Date]
)
```

### 2. Month-on-month % change

**When to use:** Compare the current month's sales with the previous month as a percentage change.

```dax
Sales MoM % =
VAR CurrentMonth = [Total Sales]
VAR PreviousMonth =
    CALCULATE (
        [Total Sales],
        DATEADD ( 'Date'[Date], -1, MONTH )
    )
RETURN
    DIVIDE ( CurrentMonth - PreviousMonth, PreviousMonth )
```

Format `Sales MoM %` as a percentage in the model.

### 3. Year-on-year % change (SAMEPERIODLASTYEAR)

**When to use:** Compare sales with the same period last year to see annual growth.

```dax
Sales YoY % =
VAR CurrentPeriod = [Total Sales]
VAR SamePeriodLastYear =
    CALCULATE (
        [Total Sales],
        SAMEPERIODLASTYEAR ( 'Date'[Date] )
    )
RETURN
    DIVIDE ( CurrentPeriod - SamePeriodLastYear, SamePeriodLastYear )
```

### 4. Running total

**When to use:** Show a cumulative total over time in a chart or table, respecting slicer selections.

```dax
Running Total Sales =
VAR CurrentDate = MAX ( 'Date'[Date] )
RETURN
    CALCULATE (
        [Total Sales],
        FILTER (
            ALLSELECTED ( 'Date'[Date] ),
            'Date'[Date] <= CurrentDate
        )
    )
```

### 5. Rank products by sales (RANKX)

**When to use:** Rank products from highest to lowest sales, for example in a Top N table.

```dax
Product Sales Rank =
RANKX (
    ALL ( 'Product'[Product Name] ),
    [Total Sales],
    ,
    DESC,
    DENSE
)
```

### 6. Percentage of total

**When to use:** Show each category's share of overall sales, ignoring the category filter.

```dax
Sales % of Total =
DIVIDE (
    [Total Sales],
    CALCULATE (
        [Total Sales],
        ALL ( 'Product'[Category] )
    )
)
```

### 7. Dynamic title / selected value (SELECTEDVALUE)

**When to use:** Build a dynamic chart or card title from a slicer selection, with a fallback when nothing is selected.

```dax
Selected Category Title =
"Sales — " &
    SELECTEDVALUE ( 'Product'[Category], "All Categories" )
```

## SQL patterns

### 8. Remove duplicates with ROW_NUMBER() in a CTE

**When to use:** Keep only the latest record per key when source data contains duplicates.

```sql
WITH ranked AS (
    SELECT
        *,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id, order_date
            ORDER BY updated_at DESC
        ) AS rn
    FROM orders
)
SELECT *
FROM ranked
WHERE rn = 1;
```

### 9. Top N per group with ROW_NUMBER() PARTITION BY

**When to use:** Get the top 3 products by sales within each category.

```sql
WITH ranked AS (
    SELECT
        category,
        product_name,
        SUM(sales_amount) AS total_sales,
        ROW_NUMBER() OVER (
            PARTITION BY category
            ORDER BY SUM(sales_amount) DESC
        ) AS rn
    FROM sales
    GROUP BY category, product_name
)
SELECT category, product_name, total_sales
FROM ranked
WHERE rn <= 3
ORDER BY category, rn;
```

### 10. Month-over-month comparison with LAG()

**When to use:** Compare each month's sales with the previous month directly in SQL for validation.

```sql
WITH monthly AS (
    SELECT
        DATEFROMPARTS(YEAR(order_date), MONTH(order_date), 1) AS month_start,
        SUM(sales_amount) AS total_sales
    FROM orders
    GROUP BY DATEFROMPARTS(YEAR(order_date), MONTH(order_date), 1)
)
SELECT
    month_start,
    total_sales,
    LAG(total_sales) OVER (ORDER BY month_start) AS previous_month_sales,
    total_sales - LAG(total_sales) OVER (ORDER BY month_start) AS mom_change
FROM monthly
ORDER BY month_start;
```

## Topics covered

- Time intelligence: YTD, MTD, same period last year, month-on-month change
- Running totals and ranking with DAX
- CTEs and window functions (`ROW_NUMBER`, `RANK`, `LAG`, `SUM() OVER`) in SQL
- Validation and reconciliation queries for Power BI semantic models
