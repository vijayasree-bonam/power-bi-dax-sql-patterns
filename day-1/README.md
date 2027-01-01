# Day 1 - Interview Preparation Notes

## Self Introduction

Final 1-minute version:

> Thank you for taking the time to speak with me today. I'm Vijayasree, a Power BI Developer at Infosys with around 4 years of experience. In my current role, I work on end-to-end dashboard development — understanding business requirements, connecting to data sources, transforming data with Power Query, validating with SQL, creating DAX measures and publishing reports in Power BI Service. I've developed 15+ dashboards and migrated reports from Tableau and Azure Databricks to Power BI. I'm also PL-300 certified. Now I'm looking for an opportunity to grow as a Power BI Developer.

## DAX Patterns

### 1. Total Sales and Year-to-Date (YTD) Sales

```dax
Total Sales =
SUM ( Sales[Amount] )
```

```dax
YTD Sales =
TOTALYTD ( [Total Sales], 'Date'[Date] )
```

Notes:

- Time intelligence needs a separate Date table related to the Sales date.
- `TOTALYTD` is a shortcut with `CALCULATE` inside it.

### 2. Month-over-Month (MoM) % Change

```dax
MoM % Change =
VAR CurrentSales = [Total Sales]
VAR PreviousSales =
    CALCULATE (
        [Total Sales],
        PREVIOUSMONTH ( 'Date'[Date] )
    )
RETURN
    DIVIDE ( CurrentSales - PreviousSales, PreviousSales )
```

Notes:

- `PREVIOUSMONTH` returns dates, so it goes inside `CALCULATE`.
- Do not multiply by 100; format the measure as a percentage.
- `DIVIDE` avoids divide-by-zero errors.

### 3. Year-over-Year (YoY) % Change

```dax
YoY % Change =
VAR CurrentSales = [Total Sales]
VAR PreviousYearSales =
    CALCULATE (
        [Total Sales],
        SAMEPERIODLASTYEAR ( 'Date'[Date] )
    )
RETURN
    DIVIDE ( CurrentSales - PreviousYearSales, PreviousYearSales )
```

This uses the same pattern as MoM % Change, with `SAMEPERIODLASTYEAR` in place of `PREVIOUSMONTH`.

## SQL Questions and Solutions

### 1. Orders above 10000 sorted by date

```sql
SELECT Date, Orders, Amount
FROM Sales
WHERE Amount > 10000
ORDER BY Date ASC;
```

### 2. Total sales by region, highest first

```sql
SELECT Region, SUM(Amount) AS TotalSales
FROM Sales
GROUP BY Region
ORDER BY TotalSales DESC;
```

### 3. Customers with total sales above 50000

```sql
SELECT CustomerName, SUM(Amount) AS TotalAmount
FROM Sales
GROUP BY CustomerName
HAVING SUM(Amount) > 50000
ORDER BY TotalAmount DESC;
```

Note: Using an alias in `HAVING` is allowed in MySQL, but not in SQL Server or standard SQL.

### 4. Second highest salary

MySQL:

```sql
SELECT DISTINCT Salary
FROM Employees
ORDER BY Salary DESC
LIMIT 1 OFFSET 1;
```

Note: `OFFSET 1` skips the first row.

SQL Server:

```sql
SELECT DISTINCT Salary
FROM Employees
ORDER BY Salary DESC
OFFSET 1 ROWS FETCH NEXT 1 ROWS ONLY;
```

### 5. Duplicate email IDs

```sql
SELECT EmailID, COUNT(EmailID) AS EmailCount
FROM Employees
GROUP BY EmailID
HAVING COUNT(EmailID) > 1;
```

### 6. Employees with their department, including employees with no department

```sql
SELECT e.*, d.DepartmentName
FROM Employees e
LEFT JOIN Departments d
    ON e.DeptID = d.DeptID;
```

A `LEFT JOIN` keeps every employee, even when there is no matching department.

### 7. Highest salary per department and top 2 per department

Highest salary per department:

```sql
WITH RankedEmployees AS (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY DeptID
               ORDER BY Salary DESC
           ) AS rn
    FROM Employees
)
SELECT *
FROM RankedEmployees
WHERE rn = 1;
```

Top 2 per department: use the same query with `WHERE rn <= 2`.

Notes:

- `PARTITION BY` ranks within each group and the rows remain.
- `GROUP BY` collapses rows into one row per group.

### 8. Latest order per customer

```sql
WITH RankedOrders AS (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY CustomerID
               ORDER BY OrderDate DESC
           ) AS rn
    FROM Orders
)
SELECT *
FROM RankedOrders
WHERE rn = 1;
```

### 9. Remove duplicates, keeping one row per customer

```sql
WITH RankedCustomers AS (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY CustomerID
               ORDER BY CustomerID
           ) AS rn
    FROM Customers
)
DELETE FROM RankedCustomers
WHERE rn > 1;
```

Note: `RANK()` gives duplicates the same rank, so it cannot be used to remove duplicates in this way; `ROW_NUMBER()` gives each row a unique number.

### 10. MySQL vs SQL Server differences

| Topic | MySQL | SQL Server |
| --- | --- | --- |
| Limit rows | `LIMIT` | `TOP` |
| Alias in `HAVING` | Allowed | Not allowed |
| Current date/time | `NOW()`, `CURDATE()` | `GETDATE()` |
| Auto-increment column | `AUTO_INCREMENT` | `IDENTITY` |
| Quoting identifiers | Backticks | Square brackets |
| Conditional expression | `IF` | `IIF` / `CASE` |
