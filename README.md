# Employee-SQL-Analysis

# Employee SQL Analysis

## Project Description
Designed and analyzed a relational Employee database 
using SQL covering real-world HR & Finance scenarios.

## Queries Covered
- Q1: Employees earning above average salary (Subquery + AVG)
- Q2: Highest salary per department (GROUP BY + MAX)
- Q3: Salary slab categorization (CASE WHEN)
- Q4: Total salary payout analysis (SUM + HAVING)
- Q5: ANY & ALL operator comparisons

## SQL Code

### Q1 - Average Salary
SELECT emp_name, department, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

### Q2 - Department Wise
SELECT department, MAX(salary), MIN(salary), 
ROUND(AVG(salary),2), COUNT(emp_id)
FROM employees
GROUP BY department;

### Q3 - CASE WHEN
SELECT emp_name, salary,
CASE
  WHEN salary >= 80000 THEN 'High Earner'
  WHEN salary >= 55000 THEN 'Mid Earner'
  ELSE 'Entry Level'
END AS salary_category
FROM employees;

### Q4 - Total Payout
SELECT department, SUM(salary)
FROM employees
GROUP BY department
HAVING SUM(salary) > 100000;

### Q5 - ANY ALL
SELECT emp_name, salary
FROM employees
WHERE salary > (
  SELECT MAX(salary) FROM employees
  WHERE department = 'HR'
);

## Tools Used
SQL · SQLite · Subqueries · Aggregate Functions
