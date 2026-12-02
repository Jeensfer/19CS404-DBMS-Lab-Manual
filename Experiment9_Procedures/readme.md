# Experiment 9: PL/SQL – Procedures and Functions

## AIM
To understand and implement procedures and functions in PL/SQL for performing various operations such as calculations, decision-making, and looping.

## THEORY

PL/SQL (Procedural Language/SQL) extends SQL by adding procedural constructs like variables, conditions, loops, procedures, and functions. Procedures and functions are subprograms that help modularize the code and improve reusability.

### Procedure

A PL/SQL procedure is a subprogram that performs a specific action. It does not return a value directly but can return values using OUT parameters.

**Syntax:**
```sql
CREATE OR REPLACE PROCEDURE procedure_name (parameters)
IS
BEGIN
   -- statements
END;
/
```

To call the procedure:

```sql
EXEC procedure_name(arguments);
```

### Function

A PL/SQL function is a subprogram that returns a single value using the RETURN keyword.

**Syntax:**
```sql
CREATE OR REPLACE FUNCTION function_name (parameters)
RETURN datatype
IS
BEGIN
   -- statements
   RETURN value;
END;
/
```

To call the function:

```sql
SELECT function_name(arguments) FROM DUAL;
```

### Key Differences:

- A procedure does not return a value directly, whereas a function must return a value.
- Functions can be called from SQL queries, whereas procedures are generally called using EXEC or from PL/SQL blocks.

---

## 1. Write a PL/SQL Procedure to Find the Square of a Number

### Steps:
- Create a procedure named `find_square`.
- Declare a parameter to accept a number.
- Calculate the square of the input number.
- Display the result using `DBMS_OUTPUT.PUT_LINE`.
- Call the procedure with a number as input.

### Program:
```sql
SET SERVEROUTPUT ON;

CREATE OR REPLACE PROCEDURE find_square(n NUMBER)
IS
BEGIN
    DBMS_OUTPUT.PUT_LINE('Square of ' || n || ' is ' || n*n);
END;
/

EXEC find_square(6);
```

**Expected Output:**
```text
Square of 6 is 36
```

---

## 2. Write a PL/SQL Function to Return the Factorial of a Number

### Steps:
- Create a function named `get_factorial`.
- Declare a parameter to accept a number.
- Use a FOR loop to calculate the factorial.
- Return the result using the RETURN statement.
- Call the function using a SELECT statement.

### Program:
```sql
CREATE OR REPLACE FUNCTION get_factorial(n NUMBER)
RETURN NUMBER
IS
    fact NUMBER := 1;
BEGIN
    FOR i IN 1..n LOOP
        fact := fact * i;
    END LOOP;

    RETURN fact;
END;
/

SELECT get_factorial(5) AS Factorial FROM DUAL;
```

**Expected Output:**
```text
FACTORIAL
---------
120
```

---

## 3. Write a PL/SQL Procedure to Check Whether a Number is Even or Odd

### Steps:
- Create a procedure named `check_even_odd`.
- Accept an input number.
- Use the MOD function to check whether the number is divisible by 2.
- Display whether it is Even or Odd.

### Program:
```sql
SET SERVEROUTPUT ON;

CREATE OR REPLACE PROCEDURE check_even_odd(n NUMBER)
IS
BEGIN
    IF MOD(n, 2) = 0 THEN
        DBMS_OUTPUT.PUT_LINE(n || ' is Even');
    ELSE
        DBMS_OUTPUT.PUT_LINE(n || ' is Odd');
    END IF;
END;
/

EXEC check_even_odd(12);
```

**Expected Output:**
```text
12 is Even
```

---

## 4. Write a PL/SQL Function to Return the Reverse of a Number

### Steps:
- Create a function named `reverse_number`.
- Accept an input number as a parameter.
- Use a WHILE loop to reverse the digits.
- Return the reversed number.
- Call the function using a SELECT statement.

### Program:
```sql
CREATE OR REPLACE FUNCTION reverse_number(n NUMBER)
RETURN NUMBER
IS
    rev NUMBER := 0;
    num NUMBER := n;
BEGIN
    WHILE num > 0 LOOP
        rev := rev * 10 + MOD(num, 10);
        num := TRUNC(num / 10);
    END LOOP;

    RETURN rev;
END;
/

SELECT reverse_number(1234) AS Reversed_Number FROM DUAL;
```

**Expected Output:**
```text
REVERSED_NUMBER
---------------
4321
```

---

## 5. Write a PL/SQL Procedure to Display the Multiplication Table of a Number

### Steps:
- Create a procedure named `print_table`.
- Accept an input number.
- Use a FOR loop from 1 to 10.
- Multiply the input number by each value.
- Display the multiplication table.

### Program:
```sql
SET SERVEROUTPUT ON;

CREATE OR REPLACE PROCEDURE print_table(n NUMBER)
IS
BEGIN
    FOR i IN 1..10 LOOP
        DBMS_OUTPUT.PUT_LINE(n || ' x ' || i || ' = ' || n*i);
    END LOOP;
END;
/

EXEC print_table(5);
```

**Expected Output:**
```text
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

---

## RESULT

Thus, the PL/SQL programs using procedures and functions were successfully written, compiled, and executed to perform calculations, decision-making, and looping operations.
