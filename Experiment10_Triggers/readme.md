# Experiment 10: PL/SQL – Triggers

## AIM
To write and execute PL/SQL trigger programs for automating actions in response to specific table events like INSERT, UPDATE, or DELETE.

---

## THEORY

A **trigger** is a stored PL/SQL block that is automatically executed or fired when a specified event occurs on a table or view. Triggers can be used for enforcing business rules, auditing changes, or automatic updates.

### Types of Triggers:
- **Before Trigger**: Executes before the operation (INSERT, UPDATE, DELETE).
- **After Trigger**: Executes after the operation.
- **Row-level Trigger**: Executes for each affected row.
- **Statement-level Trigger**: Executes once for the triggering statement.

**Basic Syntax:**
```sql
CREATE OR REPLACE TRIGGER trigger_name
BEFORE|AFTER INSERT|UPDATE|DELETE ON table_name
[FOR EACH ROW]
BEGIN
   -- trigger logic
END;
```

## 1. Write a trigger to log every insertion into a table.
**Steps:**
- Create two tables: `employees` (for storing data) and `employee_log` (for logging the inserts).
- Write an **AFTER INSERT** trigger on the `employees` table to log the new data into the `employee_log` table.

**Expected Output:**
- A new entry is added to the `employee_log` table each time a new record is inserted into the `employees` table.

```
CREATE TABLE employees (
    emp_id INTEGER PRIMARY KEY AUTOINCREMENT,
    emp_name TEXT,
    salary REAL,
    department TEXT
);

CREATE TABLE employee_log (
    log_id INTEGER PRIMARY KEY AUTOINCREMENT,
    emp_id INTEGER,
    emp_name TEXT,
    salary REAL,
    department TEXT,
    action TEXT,
    log_date DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TRIGGER after_employee_insert
AFTER INSERT ON employees
FOR EACH ROW
BEGIN
    INSERT INTO employee_log (
        emp_id,
        emp_name,
        salary,
        department,
        action
    )
    VALUES (
        NEW.emp_id,
        NEW.emp_name,
        NEW.salary,
        NEW.department,
        'INSERT'
    );
END;
INSERT INTO employees (emp_name, salary, department)
VALUES
('Rahul', 30000, 'IT'),
('Priya', 35000, 'HR'),
('Arun', 40000, 'Finance');

-- Step 5: Display employees table
SELECT * FROM employees;

-- Step 6: Display employee_log table
SELECT * FROM employee_log;
```
<img width="748" height="409" alt="image" src="https://github.com/user-attachments/assets/7dfd7b2d-1d3e-4d58-8931-a8376e3ca544" />

## 2. Write a trigger to prevent deletion of records from a sensitive table.
**Steps:**
- Write a **BEFORE DELETE** trigger on the `sensitive_data` table.
- Use `RAISE_APPLICATION_ERROR` to prevent deletion and issue a custom error message.

**Expected Output:**
- If an attempt is made to delete a record from `sensitive_data`, an error message is raised, e.g., `ERROR: Deletion not allowed on this table.`
```
CREATE TABLE sensitive_data (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT,
    email TEXT,
    confidential_info TEXT
);

INSERT INTO sensitive_data (name, email, confidential_info)
VALUES
('Rahul', 'rahul@gmail.com', 'Bank Details'),
('Priya', 'priya@gmail.com', 'Personal Records'),
('Arun', 'arun@gmail.com', 'Company Secrets');

CREATE TRIGGER prevent_delete
BEFORE DELETE ON sensitive_data
FOR EACH ROW
BEGIN
    SELECT RAISE(ABORT, 'Deletion not allowed on this table.');
END;

SELECT * FROM sensitive_data;
```
<img width="745" height="382" alt="image" src="https://github.com/user-attachments/assets/10b477ab-952c-4bec-b8a1-bcdecb14b38d" />

## 3. Write a trigger to automatically update a `last_modified` timestamp.
**Steps:**
- Add a `last_modified` column to the `products` table.
- Write a **BEFORE UPDATE** trigger on the `products` table to set the `last_modified` column to the current timestamp whenever an update occurs.

**Expected Output:**
- The `last_modified` column in the `products` table is updated automatically to the current date and time when any record is updated.
```
CREATE TABLE products (
    product_id INTEGER PRIMARY KEY AUTOINCREMENT,
    product_name TEXT,
    price REAL,
    last_modified DATETIME DEFAULT CURRENT_TIMESTAMP
);
INSERT INTO products (product_name, price)
VALUES
('Laptop', 50000),
('Mobile', 20000),
('Tablet', 15000);
CREATE TRIGGER update_last_modified
AFTER UPDATE ON products
FOR EACH ROW
BEGIN
    UPDATE products
    SET last_modified = CURRENT_TIMESTAMP
    WHERE product_id = NEW.product_id;
END;
UPDATE products
SET price = 55000
WHERE product_id = 1;
SELECT * FROM products;
```
<img width="743" height="324" alt="image" src="https://github.com/user-attachments/assets/baa97f54-79fc-40dd-9f53-87641d259b43" />


## 4. Write a trigger to keep track of the number of updates made to a table.
**Steps:**
- Create an `audit_log` table with a counter column.
- Write an **AFTER UPDATE** trigger on the `customer_orders` table to increment the counter in the `audit_log` table every time a record is updated.

**Expected Output:**
- The `audit_log` table will maintain a count of how many updates have been made to the `customer_orders` table.
```
CREATE TABLE customer_orders (
    order_id INTEGER PRIMARY KEY AUTOINCREMENT,
    customer_name TEXT,
    product_name TEXT,
    amount REAL
);
CREATE TABLE audit_log (
    id INTEGER PRIMARY KEY,
    update_count INTEGER DEFAULT 0
);
INSERT INTO audit_log (id, update_count)
VALUES (1, 0);
INSERT INTO customer_orders (customer_name, product_name, amount)
VALUES
('Rahul', 'Laptop', 50000),
('Priya', 'Mobile', 20000),
('Arun', 'Tablet', 15000);
CREATE TRIGGER count_order_updates
AFTER UPDATE ON customer_orders
FOR EACH ROW
BEGIN
    UPDATE audit_log
    SET update_count = update_count + 1
    WHERE id = 1;
END;
UPDATE customer_orders
SET amount = 55000
WHERE order_id = 1;
UPDATE customer_orders
SET amount = 25000
WHERE order_id = 2;
SELECT * FROM customer_orders;
SELECT * FROM audit_log;
```
<img width="764" height="348" alt="image" src="https://github.com/user-attachments/assets/6eba9fa9-9873-4993-a012-e541e29d49de" />

## 5. Write a trigger that checks a condition before allowing insertion into a table.
**Steps:**
- Write a **BEFORE INSERT** trigger on the `employees` table to check if the inserted salary meets a specific condition (e.g., salary must be greater than 3000).
- If the condition is not met, raise an error to prevent the insert.

**Expected Output:**
- If the inserted salary in the `employees` table is below the condition (e.g., salary < 3000), the insert operation is blocked, and an error message is raised, such as: `ERROR: Salary below minimum threshold.`
```
CREATE TABLE employees (
    emp_id INTEGER PRIMARY KEY AUTOINCREMENT,
    emp_name TEXT,
    salary REAL,
    department TEXT
);
CREATE TRIGGER check_employee_salary
BEFORE INSERT ON employees
FOR EACH ROW
WHEN NEW.salary < 3000
BEGIN
    SELECT RAISE(ABORT, 'ERROR: Salary below minimum threshold.');
END;
INSERT INTO employees (emp_name, salary, department)
VALUES ('Rahul', 5000, 'IT');
INSERT INTO employees (emp_name, salary, department)
VALUES ('Priya', 4000, 'HR');
SELECT * FROM employees;
```
<img width="756" height="306" alt="image" src="https://github.com/user-attachments/assets/5c22d0af-2628-4d3b-bea0-952d6067671e" />

## RESULT
Thus, the PL/SQL trigger programs were written and executed successfully.
