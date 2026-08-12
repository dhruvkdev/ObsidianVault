#### 1. GROUP BY

`GROUP BY` divides rows into groups based on one or more columns, and then aggregate functions (SUM, AVG, ...) operate within each group.

Ex: List all unique projects
```mysql
SELECT project
FROM employees
GROUP BY project;
```

You can group by multiple fields, like project, role.
```mysql
SELECT project, role
FROM employees
GROUP BY project, role;
```

#### Logical Execution Order in SQL

SQL queries are written in a top-down manner, SQL is a declarative language. This means the user specifies what result is needed, not how the database should process it. Internally, the database follows a logical execution order to produce the final result.

1. **FROM** (pick table)
2. **WHERE** (filter rows before grouping)
3. **GROUP BY** (make groups)
4. **Aggregate functions** (SUM, AVG, COUNT, etc.)
5. **HAVING** (filter groups after aggregation)
6. **SELECT** (final projection)
7. **ORDER BY** (final sort)

 #### 2. MIN & Max
 
`MIN()` returns the smallest value in a column. `MAX()` returns the greatest value in a column.
Ex: Minimum and maximum experience per project
```mysql
SELECT project,
       MIN(years_experience) AS min_experience,
       MAX(years_experience) AS max_experience
FROM employees
GROUP BY project;
```

#### 3. SUM & AVG

`SUM()` returns the total of all numeric values in a column. `AVG()` computes the average (mean) of a numeric column.
Ex: Total hours logged & average experience per project
```mysql
SELECT project,
       SUM(hours_logged) AS total_hours,
       AVG(years_experience) AS avg_experience
FROM employees
GROUP BY project;
```

#### 4. HAVING

HAVING filters groups after aggregation, similar to how WHERE filters individual rows before aggregation. You use HAVING when your condition depends on an aggregated value.

Ex: Projects with total hours greater than 300
```mysql
SELECT project,
       SUM(hours_logged) AS total_hours
FROM employees
GROUP BY project
HAVING SUM(hours_logged) > 300;
```
This query first groups rows by project and calculates their total logged hours. Then, HAVING filters out only the groups where total hours logged > 300

1. WHERE filters rows before grouping
2. HAVING filters aggregated results after grouping

#### COUNT() in SQL
**Scenario 1: COUNT(*)**

When you use COUNT(*), SQL counts every row, regardless of NULL values.
```mysql
SELECT COUNT(*) AS total_registrations
FROM registrations;
```
Every row is counted, even if `user_name`, email, or referrer is `NULL`.

**Scenario 2: COUNT(column)**

Counting a specific column behaves differently.
```mysql
SELECT COUNT(email) AS emails_provided
FROM registrations;
```

Here, query counts only rows where email is NOT NULL.

COUNT(column) skips NULL values, this helps measure how many users actually provided a value.


**Scenario 3: COUNT(DISTINCT column)**

Often, we want to know how many unique users exist, not how many rows.
```mysql
SELECT COUNT(DISTINCT user_name) AS unique_users
FROM registrations;
```

**Scenario 4: COUNT with GROUP BY**

To analyze data per event, we group the rows first.
```mysql
SELECT event, COUNT(*) AS registrations
FROM registrations
GROUP BY event;
```
How this works:

1. Rows are grouped by event
2. `COUNT(*)` runs separately for each group

**Scenario 5: COUNT(DISTINCT) with GROUP BY**

Now let’s count unique users per event.
```mysql
SELECT event, COUNT(DISTINCT user_name) AS unique_users
FROM registrations
GROUP BY event;
```

**Scenario 6: HAVING with COUNT**

In this scenario, registrations are first grouped by event. After that, HAVING is used to keep only those events that have more than three registrations.
```cpp
SELECT event, COUNT(*) AS registrations
FROM registrations
GROUP BY event
HAVING COUNT(*) > 3;
```

