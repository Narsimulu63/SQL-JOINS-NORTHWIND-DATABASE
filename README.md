# SQL Joins Practice using Northwind Database

##  Overview

This repository contains SQL queries demonstrating different types of joins using the **Northwind sample database**.
It includes practical examples of:

* LEFT JOIN
* RIGHT JOIN
* INNER JOIN
* FULL OUTER JOIN

These queries help in understanding how data is combined from multiple tables.

---

##  Concepts Covered

### LEFT JOIN

Returns all records from the left table and matching records from the right table.

###  RIGHT JOIN

Returns all records from the right table and matching records from the left table.

###  INNER JOIN

Returns only the matching records from both tables.

###  FULL OUTER JOIN

Returns all records when there is a match in either left or right table.

---

##  Database Used

* **Northwind Database**
* Tables used:

  * Orders
  * Order Details
  * Customers
  * Employees
  * Shippers

---


```

---
 sql query 

--Syntax--Joins
--Left Join: All the records from left table and the matching records from the right table ,will be the resultset


select * from NORTHWIND.dbo.[Order Details] od
left join NORTHWIND.dbo.orders o
on od.ProductID = od.ProductID
where od.ProductID = 51
select * from Northwind.dbo.orders o

select o.customerID,o.OrderDate from NORTHWIND.dbo.Orders o
left join Northwind.dbo.orders 
on o.EmployeeID = o.EmployeeID
where o.EmployeeID = 5

-- Right Join
--Right Join: All the records from right table and the matching records from the left table , will be the of right join

--select a.col1,a.col2 from tablea a
--right join tableb b
--on a.col = b.col
--*/


select od.OrderID,od.Quantity,od.UnitPrice,od.Discount,o.ShipCity,o.ShipCountry from NORTHWIND.dbo.[Order Details] od
right join NORTHWIND.dbo.orders o
on od.OrderID = o.OrderID
where od.OrderID = 10248

--Inner Join: Common rows or records from two or more than two tables,
--will be resultset

--Syntax or rule:

--select a.col1,a.col2,b.col3 from tablea  a
--inner join tabelb b
--on a.col1 = b.col

select od.OrderID,od.Quantity,od.UnitPrice,od.Discount,o.ShipCity,o.ShipCountry 
from NORTHWIND.dbo.Orders o
inner join NORTHWIND.dbo.[Order Details] od
on od.OrderID = o.OrderID
where od.OrderID = 10249

select * from Northwind.dbo.orders o
select * from Northwind.dbo.[Order Details]

select od.orderID,od.Quantity,o.CustomerID from NORTHWIND.dbo.orders o
inner join NORTHWIND.dbo.[Order Details] od
on od.OrderID =od.OrderID
where od.OrderID = 10250

/*
full outer join : common rows or records from two or more than two tables,will be resultset

syntax or rule:

select a.col1,a.col2,b.col3 from tablea  a
outer join tabelb b
on a.col1 = b.col
*/

/* Select the employee name and the customer name
for orders that are sent by the company 
Speedy Express to customers who live in Brussels.*/

SELECT * FROM NORTHWIND.DBO.EMPLOYEES--EMPLOYEEID,LAST NAME,FIRST NAME
SELECT * FROM NORTHWIND.DBO.CUSTOMERS--CUSTOMERID
SELECT * FROM NORTHWIND.DBO.ORDERS--ORDERID,CUSTOMERID,EMPLOYEEID
SELECT * FROM NORTHWIND.DBO.SHIPPERS--COMPANYNAME

SELECT * FROM NORTHWIND.DBO.ORDERS where ShipCountry = 'belgium'

--solution
select c.ContactName,s.CompanyName,o.ShipCity,
e.Firstname,e.Lastname
from NORTHWIND.dbo.Orders o
left join NORTHWIND.dbo.Customers c
on o.CustomerID = c.CustomerID
left join NORTHWIND.dbo.Employees e
on e.EmployeeID = o.EmployeeID 
left join NORTHWIND.dbo.Shippers s
on s.ShipperID = o.ShipVia
where s.CompanyName = 'Speedy Express' and o.ShipCity = 'Bruxelles'






















