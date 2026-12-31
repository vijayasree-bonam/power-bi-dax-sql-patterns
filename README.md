# Power BI DAX & SQL Patterns

This is my personal learning notebook of reusable DAX and SQL patterns that I commonly use while building Power BI reports. It collects generic examples for time intelligence, running totals, ranking, CTEs and window functions — no client data and no company code.

## DAX patterns

### Year-to-date sales (TOTALYTD)

```dax
Sales YTD =
TOTALYTD (
    [Total Sales],
    'Date'[Date]
)
```

### Month-on-month % change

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

## SQL patterns

### Deduplicate rows with ROW_NUMBER()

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

## Topics covered

- Time intelligence: YTD, MTD, same period last year, month-on-month change
- Running totals and ranking with DAX
- CTEs and window functions (`ROW_NUMBER`, `RANK`, `SUM() OVER`) in SQL
- Validation and reconciliation queries for Power BI semantic models
