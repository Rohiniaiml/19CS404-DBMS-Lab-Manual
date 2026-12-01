# Experiment 9: PL/SQL – Procedures and Functions

## AIM
To understand and implement procedures and functions in PL/SQL for performing various operations such as calculations, decision-making, and looping.

---

## THEORY

PL/SQL (Procedural Language/SQL) extends SQL by adding procedural constructs like variables, conditions, loops, procedures, and functions. Procedures and functions are subprograms that help modularize the code and improve reusability.

### **Procedure**
A PL/SQL **procedure** is a subprogram that performs a specific action. It does not return a value directly but can return values using `OUT` parameters.

**Syntax:**
```sql
CREATE OR REPLACE PROCEDURE procedure_name (parameters)
IS
BEGIN
   -- statements
END;
```

To call the procedure

```sql
EXEC procedure_name(arguments);
```

### **Function**
A PL/SQL **function** is a subprogram that returns a single value using the RETURN keyword.

```sql
CREATE OR REPLACE FUNCTION function_name (parameters)
RETURN datatype
IS
BEGIN
   -- statements
   RETURN value;
END;
```

To call the function:

```sql
SELECT function_name(arguments) FROM DUAL;
```

Key Differences:

-A procedure does not return a value, whereas a function must return a value.
-Functions can be called from SQL queries, procedures cannot (in most cases).

## 1. Write a PL/SQL Procedure to Find the Square of a Number

### Steps:
- Create a procedure named `find_square`.
- Declare a parameter to accept a number.
- Inside the procedure, compute the square of the input number.
- Use `DBMS_OUTPUT.PUT_LINE` to display the result.
- Call the procedure with a number as input.

**Expected Output:**  
Square of 6 is 36
```
-- Enable output
SET SERVEROUTPUT ON;

-- Create procedure
CREATE OR REPLACE PROCEDURE find_square(
    num IN NUMBER
)
IS
    result NUMBER;
BEGIN
    -- Calculate square
    result := num * num;

    -- Display result
    DBMS_OUTPUT.PUT_LINE(
        'Square of ' || num || ' is ' || result
    );
END;
/

-- Execute procedure
BEGIN
    find_square(6);
END;
/
```
<img width="671" height="233" alt="image" src="https://github.com/user-attachments/assets/6399fd96-a13b-4e6b-ae00-f5b09af30c94" />

## 2. Write a PL/SQL Function to Return the Factorial of a Number

### Steps:
- Create a function named `get_factorial`.
- Declare a parameter to accept a number.
- Use a loop to calculate the factorial.
- Return the result using the `RETURN` statement.
- Call the function using a `SELECT` statement or in an anonymous block.

**Expected Output:**  
Factorial of 5 is 120
```
-- Enable output
SET SERVEROUTPUT ON;

-- Create function
CREATE OR REPLACE FUNCTION get_factorial(
    num IN NUMBER
)
RETURN NUMBER
IS
    fact NUMBER := 1;
BEGIN
    -- Calculate factorial using loop
    FOR i IN 1..num LOOP
        fact := fact * i;
    END LOOP;

    -- Return factorial
    RETURN fact;
END;
/

-- Call the function and display output
BEGIN
    DBMS_OUTPUT.PUT_LINE(
        'Factorial of 5 is ' || get_factorial(5)
    );
END;
/
```
<img width="637" height="221" alt="image" src="https://github.com/user-attachments/assets/ffcc81a2-23d6-40f2-a522-ce82a550e6d4" />

## 3. Write a PL/SQL Procedure to Check Whether a Number is Even or Odd

### Steps:
- Create a procedure named `check_even_odd`.
- Accept an input parameter.
- Use the `MOD` function to check if the number is divisible by 2.
- Display whether it is Even or Odd using `DBMS_OUTPUT.PUT_LINE`.

**Expected Output:**  
12 is Even
```
-- Enable output
SET SERVEROUTPUT ON;

-- Create procedure
CREATE OR REPLACE PROCEDURE check_even_odd(
    num IN NUMBER
)
IS
BEGIN
    -- Check whether number is even or odd
    IF MOD(num, 2) = 0 THEN
        DBMS_OUTPUT.PUT_LINE(num || ' is Even');
    ELSE
        DBMS_OUTPUT.PUT_LINE(num || ' is Odd');
    END IF;
END;
/

-- Execute procedure
BEGIN
    check_even_odd(12);
END;
/
```
<img width="677" height="222" alt="image" src="https://github.com/user-attachments/assets/c693b60f-5f71-4ebb-975b-50a025870859" />

## 4. Write a PL/SQL Function to Return the Reverse of a Number

### Steps:
- Create a function named `reverse_number`.
- Accept an input number as parameter.
- Use a loop to reverse the digits of the number.
- Return the reversed number.
- Call the function and display the output.

**Expected Output:**  
Reversed number of 1234 is 4321
```
-- Enable output
SET SERVEROUTPUT ON;

-- Create function
CREATE OR REPLACE FUNCTION reverse_number(
    num IN NUMBER
)
RETURN NUMBER
IS
    temp NUMBER;
    rev NUMBER := 0;
    digit NUMBER;
BEGIN
    temp := num;

    -- Reverse the number using loop
    WHILE temp > 0 LOOP
        digit := MOD(temp, 10);
        rev := (rev * 10) + digit;
        temp := TRUNC(temp / 10);
    END LOOP;

    -- Return reversed number
    RETURN rev;
END;
/

-- Call the function
BEGIN
    DBMS_OUTPUT.PUT_LINE(
        'Reversed number of 1234 is ' || reverse_number(1234)
    );
END;
/
```
<img width="572" height="196" alt="image" src="https://github.com/user-attachments/assets/5f9cb692-22eb-4baf-92b4-b0bb3753f8d6" />

## 5. Write a PL/SQL Procedure to Display the Multiplication Table of a Number

### Steps:
- Create a procedure named `print_table`.
- Accept an input number.
- Use a loop from 1 to 10 to multiply the input number.
- Display the multiplication results using `DBMS_OUTPUT.PUT_LINE`.

**Expected Output:**  
Multiplication table of 5:  
5 x 1 = 5  
5 x 2 = 10  
5 x 3 = 15  
...  
5 x 10 = 50
```
-- Enable output
SET SERVEROUTPUT ON;

-- Create procedure
CREATE OR REPLACE PROCEDURE print_table(
    num IN NUMBER
)
IS
BEGIN
    -- Display multiplication table
    DBMS_OUTPUT.PUT_LINE('Multiplication table of ' || num || ':');

    -- Loop from 1 to 10
    FOR i IN 1..10 LOOP
        DBMS_OUTPUT.PUT_LINE(
            num || ' x ' || i || ' = ' || (num * i)
        );
    END LOOP;
END;
/

-- Execute procedure
BEGIN
    print_table(5);
END;
/
```
<img width="598" height="226" alt="image" src="https://github.com/user-attachments/assets/412be928-a57c-4707-b020-eb4c5707520b" />

## RESULT
Thus, the PL/SQL programs using procedures and functions were written, compiled, and executed successfully.
