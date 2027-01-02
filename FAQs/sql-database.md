# SQL/Database — Interview Q&A

## 1. Write SQL that demonstrates inner and outer joins.

**Spoken answer**

A join combines rows from two tables using a common column. Inner join gives only the rows that match in both tables. Left join gives all rows from the left table, and where there is no match the right side is NULL. Right join is the opposite, and full outer join gives everything from both. Example: customers left join orders shows every customer, even those with no orders. As a tester I use left join with IS NULL to find missing records.

**Reference / short answer**

INNER JOIN returns only matching rows; LEFT/RIGHT OUTER JOIN also keeps unmatched rows from one side with NULLs; FULL OUTER keeps both. See sql_joins in Coding_SQL.

---

## 2. Write an SQL query to find the second-highest salary.

**Spoken answer**

The simple way is: select max salary from employee where salary is less than the max salary. The inner query finds the highest, and the outer query finds the highest below it. The second way is DENSE_RANK: I rank salaries in descending order and pick rank two. I prefer DENSE_RANK because it handles two people with the same salary, and I can change two to any number for the Nth highest.

**Reference / short answer**

SELECT MAX(salary) FROM employee WHERE salary < (SELECT MAX(salary) FROM employee); or use DENSE_RANK() OVER (ORDER BY salary DESC) = 2. See Coding_SQL.

---

## 3. Find duplicate records: List emp_id values that appear more than once, with the number of occurrences.

**Spoken answer**

To find duplicates, I group by the column that should be unique and use HAVING count greater than one. That shows each repeated value and how many times it appears. To delete them and keep one, I use ROW_NUMBER with PARTITION BY that column. It numbers the copies one, two, three, and I delete the rows where the number is more than one. As a tester, I use the first query often to check data after a migration or a batch job.

**Reference / short answer**

GROUP BY the key and keep groups whose count exceeds one; HAVING filters after aggregation.

---

## 4. Find the records present in table A but missing in table B.

**Spoken answer**

I use a left join from the first table to the second, and then filter where the second table's key is NULL. Those are the rows that exist in the first table but not in the second. I can also write it with NOT EXISTS. I avoid NOT IN, because it gives wrong results when the list has a NULL. I use this to compare source and target tables, and to find orphan records.

**Reference / short answer**

SELECT a.* FROM a LEFT JOIN b ON b.id = a.id WHERE b.id IS NULL; or SELECT id FROM a EXCEPT SELECT id FROM b; or WHERE NOT EXISTS (...).

---

## 5. ROW_NUMBER vs RANK vs DENSE_RANK.

**Spoken answer**

All three give a number to each row based on an order. The difference is how they treat equal values. Take salaries 100, 100 and 90. ROW_NUMBER gives one, two, three; it never repeats. RANK gives one, one, three; it repeats and then skips. DENSE_RANK gives one, one, two; it repeats and does not skip. So for 'second highest salary' I use DENSE_RANK. With PARTITION BY, the numbering starts again for each group, like each department.

**Reference / short answer**

For values 100, 100, 90: ROW_NUMBER gives 1, 2, 3; RANK gives 1, 1, 3 (gap after ties); DENSE_RANK gives 1, 1, 2. Use PARTITION BY to restart per group.

---

## 6. WHERE vs HAVING, and the logical order of a SELECT.

**Spoken answer**

WHERE filters single rows before grouping. HAVING filters groups after grouping. GROUP BY puts rows with the same value together, so I can use count, sum or average for each group. So I cannot use count inside WHERE; I must use HAVING. Example: to find departments with more than five employees, I group by department and write HAVING count greater than five. If I only want active employees counted, that condition goes in WHERE.

**Reference / short answer**

WHERE filters rows before grouping; HAVING filters groups after aggregation. Logical order: FROM/JOIN, WHERE, GROUP BY, HAVING, SELECT, DISTINCT, ORDER BY, LIMIT.

---

## 7. How do NULLs behave in comparisons and aggregates?

**Spoken answer**

NULL means the value is missing or unknown. It is not zero and not an empty string. I cannot compare it with equals; I must write IS NULL or IS NOT NULL. Count star counts all rows, but count of a column skips NULLs, and sum and average skip them too. One common trap is NOT IN with a NULL in the list, which returns no rows. To replace NULL with a default value, I use COALESCE.

**Reference / short answer**

Any comparison with NULL is unknown, so use IS NULL / IS NOT NULL. COUNT(*) counts rows, COUNT(col) ignores NULLs, and SUM/AVG skip them. NOT IN returns nothing when the list contains a NULL - prefer NOT EXISTS. COALESCE supplies a default.

---

## 8. UNION vs UNION ALL, INTERSECT and EXCEPT/MINUS.

**Spoken answer**

Both combine the results of two select queries, and both queries must have the same number of columns with matching types. UNION removes duplicate rows, so it does extra work. UNION ALL keeps every row, including duplicates, so it is faster. I use UNION ALL when I know there are no duplicates or I want to see them, and UNION when I need only distinct rows.

**Reference / short answer**

UNION removes duplicates, UNION ALL keeps them and is faster. INTERSECT returns common rows; EXCEPT (MINUS in Oracle) returns rows in the first set that are missing from the second - handy for source-vs-target comparison.

---

## 9. What is a correlated subquery?

**Spoken answer**

A subquery is a query inside another query. A normal subquery runs once, and the outer query uses its result, like finding employees whose salary is above the overall average. A correlated subquery uses a value from the outer query, so it runs again for each outer row, like finding employees who earn more than the average of their own department. Correlated subqueries can be slow on big tables, so sometimes I rewrite them as a join.

**Reference / short answer**

A subquery that refers to the outer query and is evaluated per outer row, e.g. employees earning more than their department average: WHERE salary > (SELECT AVG(salary) FROM emp e2 WHERE e2.dept = e1.dept).

---

## 10. Primary key vs unique key vs foreign key.

**Spoken answer**

A primary key uniquely identifies each row and cannot be NULL; a table has only one. A unique key also stops duplicates, but a table can have several. A foreign key points to the primary key of another table, so I cannot add an order for a customer that does not exist. Normalisation means splitting data into tables so the same information is not repeated. As a tester, I check these rules by trying to insert duplicate or invalid data.

**Reference / short answer**

Primary key: unique and NOT NULL, one per table. Unique key: unique, may allow NULL, several per table. Foreign key: references a key in another table to enforce referential integrity. Other constraints: NOT NULL, CHECK, DEFAULT.

---

## 11. Employee with manager name (self join): Show each employee's name with the manager's name; keep employees without a manager.

**Spoken answer**

A self join is when I join a table to itself. The classic example is the employee table, where each row has a manager ID that points to another row in the same table. I give the table two names, e for employee and m for manager, and join where e's manager ID equals m's employee ID. I use a left join so the top person, who has no manager, still appears. The same pattern finds employees who earn more than their manager.

**Reference / short answer**

Join the table to itself: alias e is the employee, alias m the manager row. LEFT JOIN keeps the top-level employee.

---

## 12. What are the ACID properties?

**Spoken answer**

A transaction is a group of statements that must all succeed or all fail, like a money transfer. ACID describes it: atomic means all or nothing, consistent means the rules stay valid, isolated means transactions do not disturb each other, and durable means saved data stays after a crash. Commit saves the changes and rollback cancels them. An index makes searching faster, like the index of a book, but it makes inserts and updates a little slower.

**Reference / short answer**

Atomicity (all or nothing), Consistency (constraints hold before and after), Isolation (concurrent transactions do not interfere, per isolation level) and Durability (committed data survives a crash). COMMIT makes changes permanent; ROLLBACK undoes them; SAVEPOINT allows a partial rollback.

---

## 13. Data reconciliation: rows missing or different in target: After a migration, list source rows that are missing in the target or whose amount differs.

**Spoken answer**

After a migration or an ETL job, I compare the source and the target in steps. First the row counts. Then totals, like the sum of an amount column. Then I find the exact differences with a left join: rows that are missing in the target, and rows where a value is different. I also check in the other direction for extra rows, and I check for duplicates and NULLs. I keep these queries as a script so I can run them again.

**Reference / short answer**

LEFT JOIN keeps every source row; a NULL target key means missing, a differing value means mismatch.

---

## 14. Running total with a window function: Show each order with the running total of qty ordered by order_id.

**Spoken answer**

A running total adds up values row by row. I use a window function: SUM of the amount, OVER, ORDER BY the date or ID. Each row then shows the total from the first row up to that row, and the original rows are still there, which is different from GROUP BY. If I want a separate running total for each customer, I add PARTITION BY customer inside the OVER part.

**Reference / short answer**

An ordered window aggregate accumulates from the first row to the current row.

---

## 15. How would you validate database updates after API calls?

**Spoken answer**

After I call the API, I run a query on the database for the same record and compare it with what I sent. For a POST, I check that the row exists with the right values, including defaults and the created date. For PUT I check the changed columns, and for DELETE I check the row is gone or marked deleted. If the save is not instant, I retry the query for a few seconds. I also check that a failed request saves nothing.

**Reference / short answer**

After the call, query the database through a DB utility and compare the stored values (including defaults, timestamps and related tables) with the request and response; poll when the write is asynchronous; verify nothing is written on a failed request; clean up the data.

---
