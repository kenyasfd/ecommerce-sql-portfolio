## E-Commerce Sales Analytics — SQL Portfolio Project

A fully normalized MySQL database simulating a real-world 
e-commerce platform, complete with analytics queries, 
views, stored procedures, and performance indexes.

## Database Schema
- **6 Tables:** customers, products, categories, 
  suppliers, orders, order_items
- **3 Views:** Sales Dashboard, Inventory Status, 
  Customer Lifetime Value
- **3 Stored Procedures:** Customer orders lookup, 
  Sales report by date range, Order status updater
- **7 Indexes:** Optimized for real query performance

##  Business Questions Answered
- What is our monthly revenue trend?
- Who are our top 10 customers by lifetime spend?
- Which product categories generate the most revenue?
- Which customers have never placed an order?
- What products are low on stock?
- How do we rank customers by purchase frequency?
- What is the month-over-month revenue growth?

##  Tools Used
- MySQL 8.0
- MySQL Workbench

##  How to Run Locally
1. Open MySQL Workbench
2. Create a new schema: `CREATE DATABASE ecommerce_db;`
3. Open `ecommerce_complete.sql`
4. Run the full script

## SQL Concepts Demonstrated
| Concept | Usage |
| DDL | CREATE TABLE with constraints, PKs, FKs |
| DML | INSERT, UPDATE |
| JOINs | INNER, LEFT across 4+ tables |
| Aggregations | SUM, COUNT, AVG, GROUP BY |
| Window Functions | RANK(), DENSE_RANK(), ROW_NUMBER(), LAG() |
| CTEs | Multi-step analytics queries |
| Subqueries | Filtering with IN and correlated subqueries |
| Views | 3 reusable analytical views |
| Stored Procedures | Parameterized reporting procedures |
| Indexes | 7 performance indexes |
| CASE | Customer segmentation logic |
