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