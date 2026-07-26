# 📚 SQL Project: Online Book Store Analytics

A SQL project analyzing sales data for an online book store, using three linked tables — **Books**, **Customers**, and **Orders**. This project simulates real e-commerce analytics: extracting business insights around revenue, customer behavior, inventory, and top-performing products using SQL queries ranging from basic filtering to advanced joins and aggregations.

---

## 🎯 Objective

To practice and demonstrate SQL skills by answering real business questions such as:
- Which genres and books generate the most revenue?
- Who are the top-spending customers?
- How much stock remains after fulfilling all orders?
- Which books are ordered most frequently?

---

## 🗂️ Dataset

The project uses 3 CSV files, linked through common keys:

| File | Description | Key Columns |
|---|---|---|
| `Books.csv` | Book catalog details | `Book_ID`, Title, Genre, Author, Price, Stock, Publish_Year |
| `Customers.csv` | Customer details | `Customer_ID`, Name, City, Country |
| `Orders.csv` | Order transactions | `Book_ID`, `Customer_ID`, Quantity, Order_Date, Total_Amount |

Tables are connected via `Book_ID` and `Customer_ID`, allowing multi-table joins across the schema.

---

## 🛠️ Tools & Concepts Used

- SQL (basic to advanced)
- `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`
- `JOIN`s across multiple tables
- Aggregate functions: `SUM`, `AVG`, `COUNT`, `MAX`, `MIN`
- Subqueries
- Ranking/window-style logic for "top N" queries

---

## 🔍 Sample Queries

**1. Total revenue generated from all orders**
```sql
SELECT SUM(Total_Amount) AS Total_Revenue
FROM Orders;
```

**2. Top 3 most expensive books in the 'Fantasy' genre**
```sql
SELECT Title, Price
FROM Books
WHERE Genre = 'Fantasy'
ORDER BY Price DESC
LIMIT 3;
```

**3. Customer who spent the most on orders**
```sql
SELECT c.Name, SUM(o.Total_Amount) AS Total_Spent
FROM Orders o
JOIN Customers c ON o.Customer_ID = c.Customer_ID
GROUP BY c.Name
ORDER BY Total_Spent DESC
LIMIT 1;
```

**4. Stock remaining after fulfilling all orders**
```sql
SELECT b.Title, b.Stock - COALESCE(SUM(o.Quantity), 0) AS Remaining_Stock
FROM Books b
LEFT JOIN Orders o ON b.Book_ID = o.Book_ID
GROUP BY b.Title, b.Stock;
```

*(Full set of 20+ queries — basic and advanced — available in [`queries.sql`](./queries.sql))*

---

## 📊 Key Insights

- Identified the top-selling genres and highest-revenue-generating books
- Found top-spending customers and their order patterns
- Calculated real-time inventory status after accounting for all fulfilled orders
- Determined most frequently ordered books, useful for restocking decisions

---

## 👤 Author

**Aman Kumar Pandey**
M.Sc. Statistics | Aspiring Data Analyst
www.linkedin.com/in/aman-kumar-pandey-b50432280
