# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--
Write a query to find the names of employees that begin with ‘S’ from EmployeeInfo table.

EmpID

EmpFname

EmpLname

Department

Project

Address

DOB

Gender

1

Sanjay

Mehra

HR

P1

Hyderabad(HYD)

01/12/1976

M

2

Ananya

Mishra

Admin

P2

Delhi(DEL)

02/05/19


```sql
SELECT * FROM EmployeeInfo  WHERE EmpFname LIKE 'S%';

```

**Output:**


<img width="1086" height="204" alt="image" src="https://github.com/user-attachments/assets/1dc68eb6-f24b-448b-82cb-28b7fef18958" />

**Question 2**
---

Write a query to fetch last 5 rows in EmployeeInfo table.

EmpID

EmpFname

EmpLname

Department

Project

Address

DOB

Gender

1

Sanjay

Mehra

HR

P1

Hyderabad(HYD)

01/12/1976

M

2

Ananya

Mishra

Admin

P2

Delhi(DEL)

02/05/1968

F



```sql
SELECT * FROM EmployeeInfo ORDER BY EmpID DESC LIMIT 5;
```

**Output:**
<img width="1038" height="206" alt="image" src="https://github.com/user-attachments/assets/d38c1fda-38f9-4736-b67b-6fdb8b92ec20" />


**Question 3**
---

Write a SQL query to determine the status of decimal in the Calculations table as 'Below Average', 'Average', or 'Above Average' based on whether it is below 50, exactly 50, or above 50.

cid         name        type        notnull     dflt_value  pk
----------  ----------  ----------  ----------  ----------  ----------
0           id          INTEGER     0                       1
1           value1      REAL        0                       0
2           value2      REAL        0                       0
3           base        INTEGER     0                       0
4           exponent    INTEGER     0                       0
5           number      REAL        0                       0
6           decimal     REAL        0                       0
 

```sql
SELECT 
    id,
    decimal,
    CASE
        WHEN decimal < 50 THEN 'Below Average'
        WHEN decimal = 50 THEN 'Average'
        ELSE 'Above Average'
    END AS status
FROM Calculations;    
```

**Output:**
<img width="644" height="321" alt="image" src="https://github.com/user-attachments/assets/4e902eec-d33c-406a-b24c-5caa45513eeb" />



**Question 4**
---
write a SQL query to find details of all orders with a purchase amount less than 200 or exclude orders with an order date greater than or equal to '2012-02-10' and a customer ID less than 3009. Return ord_no, purch_amt, ord_date, customer_id and salesman_id.

Sample table: orders

ord_no      purch_amt   ord_date    customer_id  salesman_id
----------  ----------  ----------  -----------  -----------
70001       150.5       2012-10-05  3005         5002
70009       270.65      2012-09-10  3001         5005
70002       65.26       2012-10-05  3002         5001


```sql
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id
FROM orders
WHERE purch_amt < 200
   OR NOT (ord_date >= '2012-02-10' AND customer_id < 3009);
```

**Output:**
<img width="867" height="303" alt="image" src="https://github.com/user-attachments/assets/2226235b-6bff-4cdf-9746-4b6fd48652d4" />



**Question 5**
---

write a SQL query to identify customers who do not belong to the city of 'New York' or have a grade value that exceeds 100. Return customer_id, cust_name, city, grade, and salesman_id.

Sample table: customer

 customer_id |   cust_name    |    city    | grade | salesman_id 
-------------+----------------+------------+-------+-------------
        3002 | Nick Rimando   | New York   |   100 |        5001
        3007 | Brad Davis     | New York   |   200 |        5001
        3005 | Graham Zusi    | California |   200 |        5002


```sql
SELECT customer_id, cust_name, city, grade, salesman_id
FROM customer
WHERE NOT (city = 'New York' OR grade > 100);
```

**Output:**

<img width="793" height="263" alt="image" src="https://github.com/user-attachments/assets/dd92e335-ed75-4dc9-8405-f0a106d5825e" />


**Question 6**
---
Write a query to find the top 2 products with the highest discount percentage. Return product_id, original_price, discount_percentage, and discounted_price.

Sample table: Products

product_id | original_price | discount_percentage

-----------------------------------------------------------

"101" "50" "0.1"

"102" "150" "0.15"

"103" "200" "0.2"

"104" "300" "0.25"
```sql
SELECT 
     product_id,
     original_price,
     discount_percentage,
     original_price * (1 - discount_percentage) AS discounted_price
FROM 
    products
ORDER BY
    discount_percentage DESC
LIMIT 2;    
```

**Output:**
<img width="898" height="189" alt="image" src="https://github.com/user-attachments/assets/0d1fbedf-1e63-4737-9db7-6765d3f9095b" />



**Question 7**
---
Write a SQL query to calculate the discounted price for products where the discount percentage is greater than 0, and order the results by discounted_price in ascending order. Return product_id, original_price, discount_percentage, and discounted_price.

Sample table: Products

product_id | original_price | discount_percentage 

------------+----------------+--------------------- 

101 | 50.00 | 0.10 

102 | 75.00 | 0.00 

103 | 100.00 | 0.20

```sql
SELECT 
      product_id,
      original_price,
      discount_percentage,
      original_price * ( 1 - discount_percentage) AS discounted_price
FROM 
    products
WHERE 
    discount_percentage > 0
ORDER BY 
    discounted_price ASC;
      
```

**Output:**
<img width="791" height="199" alt="image" src="https://github.com/user-attachments/assets/1a7fc663-09fb-4539-bb79-7e237faba892" />


**Question 8**
---
Write a SQL query to Select all patients who was admitted in hospital for more than 3 days.

Table: Patients

name                  type
--------------------  ----------
patient_id            INT
first_name            VARCHAR(50)
last_name             VARCHAR(50)
date_of_birth         DATE
admission_date        DATE
discharge_date        DATE
doctor_id             INT
```sql
SELECT 
    first_name,
    last_name,
    (discharge_date - admission_date) AS no_of_days
FROM 
    patients
WHERE
    (discharge_date - admission_date) > 3;
    
```

**Output:**
<img width="447" height="194" alt="image" src="https://github.com/user-attachments/assets/22023a44-654a-42b4-88c0-f82cf92422c7" />

    

**Question 9**
---
Write a SQL query to find all employees who were hired on a weekend (Saturday or Sunday) from the emp table

emp table

cid         name        type        
----------  ----------  ---------- 
0           empno       INT         
1           ename       VARCHAR(100)
2           job         VARCHAR(50)
3           mgr         INT        
4           hiredate    DATE        
5           sal         DECIMAL(10,2)  
6           comm        DECIMAL(10,2)  
7           deptno      INT         
```sql
SELECT 
    ename,
    hiredate,
    CAST(strftime('%w', hiredate) AS INTEGER) AS day_of_week
FROM 
    emp
WHERE
    strftime('%w', hiredate) IN ('0', '6');
```

**Output:**
<img width="1054" height="182" alt="image" src="https://github.com/user-attachments/assets/3a7558c8-f704-4a7d-8a3c-52fca9e228e1" />


**Question 10**
---
Write a SQL query to list the employee name those are starting with ‘S’ and with five characters.

Table name: emp

name        type
----------  ----------
empno       INT
ename       VARCHAR(100)
job         VARCHAR(50)
mgr         INT
hiredate    DATE
sal         DECIMAL(10,2)
comm        DECIMAL(10,2)
deptno      INT
```sql
SELECT ename
FROM emp
WHERE ename LIKE 's____';
```

**Output:**
<img width="674" height="233" alt="image" src="https://github.com/user-attachments/assets/5ad19a21-7de6-4280-ad1e-6d99782b30d9" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
