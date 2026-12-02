# Experiment 10: PL/SQL – Triggers

## AIM
To write and execute PL/SQL trigger programs for automating actions in response to specific table events like INSERT, UPDATE, or DELETE.

## THEORY

A **trigger** is a stored PL/SQL block that is automatically executed or fired when a specified event occurs on a table or view. Triggers can be used for enforcing business rules, auditing changes, or automatic updates.

### Types of Triggers:
- **Before Trigger:** Executes before the operation (INSERT, UPDATE, DELETE).
- **After Trigger:** Executes after the operation.
- **Row-level Trigger:** Executes for each affected row.
- **Statement-level Trigger:** Executes once for the triggering statement.

**Basic Syntax:**
```sql
CREATE OR REPLACE TRIGGER trigger_name
BEFORE|AFTER INSERT|UPDATE|DELETE ON table_name
[FOR EACH ROW]
BEGIN
   -- trigger logic
END;
/
```

---

## 1. Write a trigger to log every insertion into a table.

### Steps:
- Create two tables: `employees` and `employee_log`.
- Create an AFTER INSERT trigger on the employees table.
- Insert the new employee details into the employee_log table.

### Program:
```sql
SET SERVEROUTPUT ON;

CREATE TABLE employees (
    emp_id NUMBER,
    emp_name VARCHAR2(30)
);

CREATE TABLE employee_log (
    emp_id NUMBER,
    emp_name VARCHAR2(30)
);

CREATE OR REPLACE TRIGGER log_insert
AFTER INSERT ON employees
FOR EACH ROW
BEGIN
    INSERT INTO employee_log
    VALUES (:NEW.emp_id, :NEW.emp_name);
END;
/

INSERT INTO employees VALUES (1, 'Arun');

SELECT * FROM employee_log;
```

**Expected Output:**
```text
EMP_ID   EMP_NAME
1        Arun
```

---

## 2. Write a trigger to prevent deletion of records from a sensitive table.

### Steps:
- Create a `sensitive_data` table.
- Create a BEFORE DELETE trigger.
- Use `RAISE_APPLICATION_ERROR` to prevent deletion.
- Display an error message when deletion is attempted.

### Program:
```sql
CREATE TABLE sensitive_data (
    id NUMBER,
    data VARCHAR2(30)
);

INSERT INTO sensitive_data VALUES (1, 'Important Data');

CREATE OR REPLACE TRIGGER prevent_delete
BEFORE DELETE ON sensitive_data
BEGIN
    RAISE_APPLICATION_ERROR(-20001, 'Deletion not allowed on this table.');
END;
/

DELETE FROM sensitive_data;
```

**Expected Output:**
```text
ERROR: Deletion not allowed on this table.
```

---

## 3. Write a trigger to automatically update a last_modified timestamp.

### Steps:
- Create a `products` table with a `last_modified` column.
- Create a BEFORE UPDATE trigger.
- Set the last_modified column to the current timestamp whenever an update occurs.

### Program:
```sql
CREATE TABLE products (
    product_id NUMBER,
    product_name VARCHAR2(30),
    last_modified TIMESTAMP
);

INSERT INTO products VALUES (1, 'Laptop', SYSTIMESTAMP);

CREATE OR REPLACE TRIGGER update_time
BEFORE UPDATE ON products
FOR EACH ROW
BEGIN
    :NEW.last_modified := SYSTIMESTAMP;
END;
/

UPDATE products SET product_name = 'Computer'
WHERE product_id = 1;

SELECT * FROM products;
```

**Expected Output:**
```text
PRODUCT_ID   PRODUCT_NAME   LAST_MODIFIED
1            Computer       Current Timestamp
```

---

## 4. Write a trigger to keep track of the number of updates made to a table.

### Steps:
- Create a `customer_orders` table.
- Create an `audit_log` table with a counter column.
- Create an AFTER UPDATE trigger.
- Increment the counter whenever a record is updated.

### Program:
```sql
CREATE TABLE customer_orders (
    order_id NUMBER,
    amount NUMBER
);

CREATE TABLE audit_log (
    update_count NUMBER
);

INSERT INTO audit_log VALUES (0);
INSERT INTO customer_orders VALUES (1, 500);

CREATE OR REPLACE TRIGGER count_updates
AFTER UPDATE ON customer_orders
BEGIN
    UPDATE audit_log
    SET update_count = update_count + 1;
END;
/

UPDATE customer_orders SET amount = 600
WHERE order_id = 1;

SELECT * FROM audit_log;
```

**Expected Output:**
```text
UPDATE_COUNT
1
```

---

## 5. Write a trigger that checks a condition before allowing insertion into a table.

### Steps:
- Create a BEFORE INSERT trigger on the employees table.
- Check whether the salary is greater than 3000.
- If the salary is below 3000, raise an error.
- Allow insertion only when the condition is satisfied.

### Program:
```sql
CREATE TABLE employee_salary (
    emp_id NUMBER,
    emp_name VARCHAR2(30),
    salary NUMBER
);

CREATE OR REPLACE TRIGGER check_salary
BEFORE INSERT ON employee_salary
FOR EACH ROW
BEGIN
    IF :NEW.salary < 3000 THEN
        RAISE_APPLICATION_ERROR(-20002, 'Salary below minimum threshold.');
    END IF;
END;
/

INSERT INTO employee_salary VALUES (1, 'Arun', 5000);
INSERT INTO employee_salary VALUES (2, 'Bala', 2000);
```

**Expected Output:**
```text
First record inserted successfully.

ERROR: Salary below minimum threshold.
```

---

## RESULT

Thus, the PL/SQL trigger programs were successfully written and executed to automate INSERT, UPDATE, and DELETE operations and enforce conditions using triggers.
