# 📘 SQL Queries Documentation

This document provides an overview and examples of various SQL queries performed on the `employees` table. These examples demonstrate common aggregate functions, string manipulations, and data retrieval techniques.

## Table of Contents
- 🔹 [Aggregate Functions 🎉](#aggregate-functions-)
- 🔹 [User Account Queries 👤](#user-account-queries-)
- 🔹 [Employee Data Queries 📋](#employee-data-queries-)

---

## 🔹 Aggregate Functions 🎉

1. **Average Salary 📊**  

```
SELECT AVG(salary) FROM employees;
```

---

2. **Minimum Salary 📉**

```
SELECT MIN(salary) FROM employees;
```

---

3. **Maximum Salary 📈**

```
SELECT MAX(salary) FROM employees;
```

---

4. **Sum of Salaries 💰**

```
SELECT SUM(salary) FROM employees;
```

---

5. **Count of Employees 👥**

```
SELECT COUNT(*) FROM employees;
```

---

6. **Count with Department ID 🏢**

```
SELECT COUNT(DEPARTMENT_ID) FROM hr.employees;
```

---

7. **Multiple Aggregates 🔢**

```
SELECT COUNT(*), SUM(salary), MAX(salary), AVG(salary) FROM employees;
```

---

8. **Count of Employees 📊**

```
SELECT COUNT(EMPLOYEE_ID) FROM hr.employees;
```

---

9. **Count of Employees with Commission 📈**

```
SELECT COUNT(COMMISSION_PCT) FROM hr.employees;
```

---

10. **Count of Users 📋**

```
SELECT COUNT(USERNAME) FROM dba_users;
```

---



## 🔹 String Functions 🌟

1. **Position of Character 🔍**

```
SELECT FIRST_NAME, INSTR(FIRST_NAME, 'e') FROM employees;
```

---
2. **Uppercase Last Name 🔤**

```
SELECT FIRST_NAME, UPPER(LAST_NAME) "name" FROM employees;
```

---


## 🔹 User Account Queries 👤

1. **Describe dba_users Table 🔍**  

```
DESC dba_users;
```

---

2. **Select All Usernames 📋**  

```
SELECT username FROM dba_users;
```

---


3. **Select User Details with Formatting 📊**  

```
SELECT username FROM dba_users;
```

---
4. **Select User Details with Formatting 📊**  

```
COL USERNAME FOR A20
SET LINE 200 PAGES 200
SELECT USERNAME, USER_ID, ACCOUNT_STATUS, EXPIRY_DATE, CREATED, LAST_LOGIN FROM dba_users;
```

---

5. **Select User Details for 'AISHI' 📋**

```
SELECT USERNAME, USER_ID, ACCOUNT_STATUS, CREATED, LAST_LOGIN FROM dba_users WHERE USERNAME LIKE 'AISHI';
```

---

