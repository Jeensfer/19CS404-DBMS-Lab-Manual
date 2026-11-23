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
-- How many doctors specialize in each medical specialty?
Sample table:Doctors Table
<img width="1039" height="162" alt="image" src="https://github.com/user-attachments/assets/40fdcf70-1967-4694-ad29-073ee46a0ebf" />



```sql
--
SELECT specialty,count(*) AS TotalDocto from Doctors
GROUP BY Specialty;
```

**Output:**

<img width="492" height="476" alt="image" src="https://github.com/user-attachments/assets/d758f52c-2bfc-41f8-b1c8-7453e978a81c" />


**Question 2**
---
-- How many medical records are there for each patient?

Sample table:MedicalRecords Table
<img width="1089" height="164" alt="image" src="https://github.com/user-attachments/assets/43a78bc8-afe6-4e79-a022-27a81342f16e" />


```sql
--
select PatientID, COUNT(*) AS TotalRecords FROM MedicalRecords
GROUP BY PatientID;
```

**Output:**

<img width="421" height="455" alt="image" src="https://github.com/user-attachments/assets/ac30aabb-6efc-479f-9abe-81722365fd5b" />


**Question 3**
---
-- How many patients are there in each city?

Sample table: Patients Table
<img width="1076" height="161" alt="image" src="https://github.com/user-attachments/assets/ec8e059a-c75c-4a67-b3f4-b913ca2c371c" />


```sql
--
SELECT Address, count(*) AS TotalPatients FROM Patients
GROUP BY Address;
```

**Output:**

<img width="442" height="287" alt="image" src="https://github.com/user-attachments/assets/3c230958-4037-42e8-a696-036fb8b3b206" />


**Question 4**
---
-- Write a SQL query to count the number of customers. Return number of customers.

Sample table: customer

customer_id |   cust_name    |    city    | grade | salesman_id 

-------------+----------------+------------+-------+-------------

        3002 | Nick Rimando   | New York   |   100 |        5001

        3007 | Brad Davis     | New York   |   200 |        5001

        3005 | Graham Zusi    | California |   200 |        5002

```sql
--
select COUNT(*) AS COUNT FROM Customer;
```

**Output:**

<img width="246" height="205" alt="image" src="https://github.com/user-attachments/assets/4832cd37-e20e-4ed8-999c-6b02ccd7535e" />


**Question 5**
---
-- Write a SQL query to find Who has the highest income among employee living in California?

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER

```sql
--
SELECT name, max(income) FROM employee
WHERE city = 'California';
```

**Output:**

<img width="417" height="209" alt="image" src="https://github.com/user-attachments/assets/139ff251-6d10-4458-8cf0-1a8a2143fab3" />


**Question 6**
---
-- Write a SQL query to find the total amount of fruits with a unit type of 'LB'.

Note: Inventory attribute contains amount of fruits

Table: fruits

name        type
----------  ----------
id          INTEGER
name        TEXT
unit        TEXT
inventory   INTEGER
price       REAL

```sql
--
SELECT SUM(inventory) AS total FROM fruits
WHERE unit = 'LB';
```

**Output:**

<img width="236" height="206" alt="image" src="https://github.com/user-attachments/assets/804337ff-0999-41c0-83d3-4fe07fc76e2f" />


**Question 7**
---
-- Write a SQL query to find the minimum purchase amount.

Sample table: orders

ord_no      purch_amt   ord_date    customer_id  salesman_id

----------  ----------  ----------  -----------  -----------

70001       150.5       2012-10-05  3005         5002

70009       270.65      2012-09-10  3001         5005

70002       65.26       2012-10-05  3002         5001

```sql
--
SELECT MIN(purch_amt) AS MINIMUM FROM orders;
```

**Output:**

<img width="245" height="203" alt="image" src="https://github.com/user-attachments/assets/5155fb25-2a69-4ce1-a0d7-972a1d413b62" />


**Question 8**
---
-- Write the SQL query that accomplishes the grouping of data by addresses, calculates the sum of salaries for each address, and excludes addresses where the total salary sum is not greater than 2000.

Sample table: customer1
<img width="992" height="173" alt="image" src="https://github.com/user-attachments/assets/71394d43-7f24-4fad-9875-26df9a37f7af" />


```sql
--
SELECT address, SUM(salary) FROM customer1
GROUP BY address HAVING SUM(salary)>2000;
```

**Output:**

<img width="404" height="327" alt="image" src="https://github.com/user-attachments/assets/9221c98d-1b60-4738-ae95-457c2a2edb03" />
  

**Question 9**
---
-- Write the SQL query that achieves the grouping of data by age, calculates the minimum income for each age group, and includes only those age groups where the minimum income is less than 1,000,000.

Sample table: employee
<img width="1011" height="215" alt="image" src="https://github.com/user-attachments/assets/63da5eef-d9ad-4dbd-a6da-2b8a4adb0ef4" />


```sql
--
SELECT age, MIN(Income) AS Income FROM employee
GROUP BY age 
HAVING MIN(Income)<1000000;
```

**Output:**

<img width="413" height="303" alt="image" src="https://github.com/user-attachments/assets/668c34a0-fd52-4a9a-ac73-498c3bad0a34" />


**Question 10**
---
-- Write the SQL query that accomplishes the grouping of data by age, calculates the total income for each age group, and includes only those age groups where the total income sum is greater than 1,000,000.

Sample table: employee
<img width="1011" height="215" alt="image" src="https://github.com/user-attachments/assets/ad5d2691-5c5a-481d-9dbf-f28593a37311" />


```sql
--
SELECT age, SUM(income) FROM employee
GROUP BY age
HAVING SUM(income)>1000000;
```

**Output:**

<img width="411" height="279" alt="image" src="https://github.com/user-attachments/assets/630b7266-dc19-487a-96aa-93a7746ffd5d" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
