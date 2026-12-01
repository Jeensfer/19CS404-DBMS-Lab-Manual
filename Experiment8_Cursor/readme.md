# Experiment 8: PL/SQL Cursor Programs

## AIM
To write and execute PL/SQL programs using cursors and exception handling to manage runtime errors effectively and display appropriate messages.

## THEORY

In PL/SQL, cursors are used to handle query result sets row-by-row.

There are two types of cursors:

- Implicit Cursors: Automatically created by PL/SQL.
- Explicit Cursors: Declared and controlled by the programmer.

Types of Explicit Cursors:

1. Simple Cursor: Used to fetch multiple rows.
2. Parameterized Cursor: Accepts parameters to filter data.
3. Cursor FOR Loop: Simplifies cursor operations.
4. %ROWTYPE Cursor: Fetches an entire row into a record.
5. Cursor with FOR UPDATE: Used to lock and update rows.

**Syntax:**
```sql
DECLARE
   <declarations section>
BEGIN
   <executable command(s)>
EXCEPTION
   <exception handling>
END;
/
```

### Basic Components of PL/SQL Block:

- DECLARE: Used to declare variables.
- BEGIN: Contains executable statements.
- EXCEPTION: Handles runtime errors.
- END: Marks the end of the block.

**Exception Handling**

Exception handling is used to manage runtime errors in PL/SQL programs.

### Types of Exceptions:

- Predefined Exceptions: Common errors such as NO_DATA_FOUND and ZERO_DIVIDE.
- User-defined Exceptions: Exceptions declared by the programmer.
- WHEN OTHERS: Handles all other errors.

---

## Question 1: Simple Cursor with Exception Handling

**Write a PL/SQL program using a simple cursor to fetch employee names and designations from the employees table.**

### Steps:

- Create an employees table.
- Insert sample employee details.
- Declare a simple cursor.
- Fetch and display employee names and designations.
- Handle exceptions.

### Program:
```sql
SET SERVEROUTPUT ON;

CREATE TABLE employees (
    emp_id NUMBER,
    emp_name VARCHAR2(30),
    designation VARCHAR2(30)
);

INSERT INTO employees VALUES (1, 'Arun', 'Manager');
INSERT INTO employees VALUES (2, 'Bala', 'Developer');
INSERT INTO employees VALUES (3, 'David', 'Analyst');

COMMIT;

DECLARE
    CURSOR c1 IS SELECT * FROM employees;
    v_emp employees%ROWTYPE;
BEGIN
    OPEN c1;
    LOOP
        FETCH c1 INTO v_emp;
        EXIT WHEN c1%NOTFOUND;

        DBMS_OUTPUT.PUT_LINE(v_emp.emp_name || ' ' || v_emp.designation);
    END LOOP;
    CLOSE c1;
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

**Expected Output:**
```text
Arun Manager
Bala Developer
David Analyst
```

---

## Question 2: Parameterized Cursor with Exception Handling

**Write a PL/SQL program using a parameterized cursor to display employees whose salary is within a given range.**

### Steps:

- Add a salary column to the employees table.
- Insert salary values.
- Declare a parameterized cursor.
- Fetch employees within the salary range.
- Display the employee details.

### Program:
```sql
SET SERVEROUTPUT ON;

ALTER TABLE employees ADD salary NUMBER;

UPDATE employees SET salary = 50000 WHERE emp_id = 1;
UPDATE employees SET salary = 30000 WHERE emp_id = 2;
UPDATE employees SET salary = 40000 WHERE emp_id = 3;

COMMIT;

DECLARE
    CURSOR c1(low NUMBER, high NUMBER) IS
        SELECT * FROM employees
        WHERE salary BETWEEN low AND high;
BEGIN
    FOR emp IN c1(30000, 45000) LOOP
        DBMS_OUTPUT.PUT_LINE(emp.emp_name || ' ' || emp.salary);
    END LOOP;
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

**Expected Output:**
```text
Bala 30000
David 40000
```

---

## Question 3: Cursor FOR Loop with Exception Handling

**Write a PL/SQL program using a cursor FOR loop to display employee names and department numbers.**

### Steps:

- Add a dept_no column to the employees table.
- Insert department numbers.
- Declare a cursor.
- Use a FOR loop to display employee names and department numbers.
- Handle exceptions.

### Program:
```sql
SET SERVEROUTPUT ON;

ALTER TABLE employees ADD dept_no NUMBER;

UPDATE employees SET dept_no = 10 WHERE emp_id = 1;
UPDATE employees SET dept_no = 20 WHERE emp_id = 2;
UPDATE employees SET dept_no = 10 WHERE emp_id = 3;

COMMIT;

DECLARE
    CURSOR c1 IS SELECT emp_name, dept_no FROM employees;
BEGIN
    FOR emp IN c1 LOOP
        DBMS_OUTPUT.PUT_LINE(emp.emp_name || ' ' || emp.dept_no);
    END LOOP;
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

**Expected Output:**
```text
Arun 10
Bala 20
David 10
```

---

## Question 4: Cursor with %ROWTYPE and Exception Handling

**Write a PL/SQL program using %ROWTYPE to fetch and display complete employee records.**

### Steps:

- Use the existing employees table.
- Declare a cursor to fetch employee records.
- Use %ROWTYPE to store the records.
- Display employee details.
- Handle exceptions.

### Program:
```sql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR c1 IS SELECT * FROM employees;
    v_emp employees%ROWTYPE;
BEGIN
    OPEN c1;
    LOOP
        FETCH c1 INTO v_emp;
        EXIT WHEN c1%NOTFOUND;

        DBMS_OUTPUT.PUT_LINE(
            v_emp.emp_id || ' ' ||
            v_emp.emp_name || ' ' ||
            v_emp.designation || ' ' ||
            v_emp.salary
        );
    END LOOP;
    CLOSE c1;
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

**Expected Output:**
```text
1 Arun Manager 50000
2 Bala Developer 30000
3 David Analyst 40000
```

---

## Question 5: Cursor with FOR UPDATE Clause and Exception Handling

**Write a PL/SQL program using a cursor with FOR UPDATE to update the salary of employees in a specific department.**

### Steps:

- Use the employees table containing salary and dept_no.
- Declare a cursor with FOR UPDATE.
- Update the salary of employees in department 10.
- Display the updated employee names.
- Handle exceptions.

### Program:
```sql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR c1 IS
        SELECT * FROM employees
        WHERE dept_no = 10
        FOR UPDATE;
BEGIN
    FOR emp IN c1 LOOP
        UPDATE employees
        SET salary = salary + 5000
        WHERE CURRENT OF c1;

        DBMS_OUTPUT.PUT_LINE('Salary updated for ' || emp.emp_name);
    END LOOP;

    COMMIT;
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

**Expected Output:**
```text
Salary updated for Arun
Salary updated for David
```

---

## RESULT

Thus, the PL/SQL programs using simple cursors, parameterized cursors, cursor FOR loops, %ROWTYPE cursors, and FOR UPDATE clauses were successfully written and executed with exception handling.
