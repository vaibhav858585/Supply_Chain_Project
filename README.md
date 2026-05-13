# Supply_Chain_Project
USE mahendra;

SELECT * FROM customer;

# Customer count
SELECT COUNT(*) 
FROM customer;

# Stores Count
SELECT COUNT(*)
FROM d_store;

# Sales Data Check
SELECT *
FROM f_sales;

# Purchase Method Analysis
SELECT `Purchase Method`, COUNT(*) AS Total_Orders
FROM f_sales
GROUP BY `Purchase Method`;

# Total Orders
SELECT COUNT(*) AS Total_Orders
FROM f_sales;

# Order By Purchase Method
SELECT `Purchase Method`, COUNT(*) AS Total_Orders
FROM f_sales
GROUP BY `Purchase Method`;

# customer By State
SELECT `Cust State`, COUNT(*) AS Total_Customers
FROM customer
GROUP BY `Cust State`
ORDER BY Total_Customers DESC;

# Stores By Region
SELECT `Store Region`, COUNT(*) AS Total_Stores
FROM d_store
GROUP BY `Store Region`;

# Inventory Stock By Product Group
SELECT `Product Group`, SUM(`Quantity on Hand`) AS Total_Stock
FROM f_inventory_adjusted
GROUP BY `Product Group`;

# Average Product Price
SELECT AVG(Price) AS Average_Product_Price
FROM f_inventory_adjusted;

# Order By Year
SELECT YEAR(Date) AS Order_Year, COUNT(*) AS Total_Orders
FROM f_sales
GROUP BY YEAR(Date)
ORDER BY Order_Year;

# Customer Gender Analysis
SELECT `Cust Gender`, COUNT(*) AS Total_Customers
FROM customer
GROUP BY `Cust Gender`;

#Customer+sales Join
SELECT c.`Cust Name`, s.`Order Number`, s.`Purchase Method`
FROM customer c
JOIN f_sales s
ON c.`Cust Key` = s.`Cust Key`;
 
# Store+Sales Analysis
SELECT s.`Store Key`, COUNT(f.`Order Number`) AS Total_Orders
FROM d_store s
JOIN f_sales f
ON s.`Store Key` = f.`Store Key`
GROUP BY s.`Store Key`;

# Customer state wise orders
SELECT c.`Cust State`, COUNT(s.`Order Number`) AS Total_Orders
FROM customer c
JOIN f_sales s
ON c.`Cust Key` = s.`Cust Key`
GROUP BY c.`Cust State`
ORDER BY Total_Orders DESC;

# Order by store Region
SELECT d.`Store Region`, COUNT(f.`Order Number`) AS Total_Orders
FROM d_store d
JOIN f_sales f
ON d.`Store Key` = f.`Store Key`
GROUP BY d.`Store Region`;

# Top 10 Customers
SELECT c.`Cust Name`, COUNT(s.`Order Number`) AS Total_Orders
FROM customer c
JOIN f_sales s
ON c.`Cust Key` = s.`Cust Key`
GROUP BY c.`Cust Name`
ORDER BY Total_Orders DESC
LIMIT 10;
