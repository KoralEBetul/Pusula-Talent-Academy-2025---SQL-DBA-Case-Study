# Pusula-Talent-Academy-2025---SQL-DBA-Case-Study 

## Question 1: Performance & Scalability Analysis in Hospital Data  

### a) What could be the reasons for the performance degradation?  
- Since millions of rows have been added over 5 years, the table has grown very large, and queries naturally slowed down.  
- Frequently used fields may not have indexes. For example, if there is no index on **PatientId**, the system is forced to scan millions of rows one by one each time.  
- Queries may have been written inefficiently. For instance, using `SELECT *` causes all data to be unnecessarily fetched, which overloads the system.  

### b) What improvements would you suggest for better sustainability?  
- Add appropriate indexes on frequently used fields (e.g., `PatientId`, `ProcedureDate`).  
- Partition the table by year, which simplifies both maintenance and query performance.  
- Implement archiving: old records can be moved to a separate table. Triggers or scheduled jobs can be used to automate this process.  

### c) Do you think using the table in this way for 5 years was the correct approach? Why or why not?  
- **Short-term:** Yes. Initially, storing everything in a single table provided a simple and fast solution.  
- **Long-term:** No. It was clear that millions of rows would accumulate after 5 years. Therefore, archiving and partitioning should have been applied earlier.  

---

## Question 2: Index Strategy & Query Optimization Thinking  

### a) What performance problems might arise from this query?  
- `LIKE '%ahmet%'` prevents index usage → database must scan all rows.  
- `YEAR(RegistrationDate) = 2024` disables the index because the column is transformed.  
- `LOWER(FullName)` forces the database to process every row → query becomes slower.  

### b) How would you optimize this query and/or the table structure?  
- Select only the required columns instead of using `SELECT *`.  
- Use a range condition for dates instead of `YEAR()`:  

```sql
WHERE RegistrationDate >= '2024-01-01'  
  AND RegistrationDate < '2025-01-01'
```
→ This allows the index on the date column to be used.

For the FullName field:

Store names in a consistent format (all lowercase/uppercase).

Or use a BEFORE INSERT TRIGGER to enforce formatting automatically.
  
### c) Are there any improvements that could be made on the application side?

Provide users with smarter search options, e.g., Ahmet% instead of %ahmet%.

Let users select a date range instead of only a year filter.

## Question 3: T-SQL Query Challenge (Hospital Sales Example)
### a) Write a query that returns, per year and per product, the total sales amount (Price × Quantity) and the total quantity.
```sql
SELECT 
    YEAR(s.SatisTarihi) AS SalesYear,
    u.UrunAdi AS Product,
    SUM(u.Fiyat * s.Adet) AS TotalSales,
    SUM(s.Adet) AS TotalQuantity
FROM Satis s
JOIN Urun u ON s.UrunID = u.UrunID
GROUP BY YEAR(s.SatisTarihi), u.UrunAdi
ORDER BY SalesYear, Product;
```
Note: To verify proper grouping by year, sales data for 2025 was added. Therefore, the query results will also include 2025 data.

<img width="539" height="214" alt="image" src="https://github.com/user-attachments/assets/42adb39e-c71e-4a1c-bfe2-0983aeb4f580" />


### b) For each year, identify the product with the highest sales amount.
```sql
SELECT s.SatisYili, s.UrunAdi, s.ToplamSatis
FROM (
    SELECT 
        YEAR(s.SatisTarihi) AS SatisYili,
        u.UrunAdi,
        SUM(u.Fiyat * s.Adet) AS ToplamSatis
    FROM Satis s
    JOIN Urun u ON s.UrunID = u.UrunID
    GROUP BY YEAR(s.SatisTarihi), u.UrunAdi
) AS s
WHERE s.ToplamSatis = (
    SELECT MAX(t.ToplamSatis)
    FROM (
        SELECT SUM(u2.Fiyat * s2.Adet) AS ToplamSatis
        FROM Satis s2
        JOIN Urun u2 ON s2.UrunID = u2.UrunID
        WHERE YEAR(s2.SatisTarihi) = s.SatisYili
        GROUP BY u2.UrunAdi
    ) AS t
);
```
<img width="413" height="158" alt="image" src="https://github.com/user-attachments/assets/532980e9-68cd-4a6d-b27b-6ae56e561377" />

### c) Write a query to list products that were never sold.
```sql
SELECT u.UrunAdi AS [Unsold Products]
FROM Urun u
LEFT JOIN Satis s ON u.UrunID = s.UrunID
WHERE s.UrunID IS NULL;
```
Note: To check whether unsold products are correctly listed, a "Mousepad" record was added.

<img width="344" height="122" alt="image" src="https://github.com/user-attachments/assets/9b2d31e8-d557-442d-b499-46d812a802fe" />


