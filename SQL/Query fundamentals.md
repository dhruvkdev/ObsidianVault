*SELECT*: which columns to show
*FROM*: where to read from
*WHERE*: which rows to keep
*ORDER BY*: how to sort
*LIMIT/OFFSET*: how many rows to return
*DISTINCT*: whether to remove duplicates
*AS(alias)*: how to rename tables/columns in output.

#### Comparison operators

|Operator|Meaning|Example|
|---|---|---|
|**<**|Less than|population < 50000000|
|**>**|Greater than|salary > 30000|
|**<=**|Less than or equal to|age <= 18|
|**>=**|Greater than or equal to|marks >= 90|
|**=**|Equal to|city = 'Delhi'|
|**<>** / **!=**|Not equal to|status != 'active'|

##### NULLIF
`NULLIF()` is a function used to compare two expressions. If both expressions are equal, it returns `NULL`. Otherwise, it returns the first expression.

**Syntax:**

`NULLIF(value1, value2)`

One of the most common uses of `NULLIF()` is preventing division-by-zero errors. Instead of dividing directly by a value that might be `0`, we first convert `0` into `NULL`. Since dividing by `NULL` produces `NULL` rather than an error, the query executes safely.
```mysql
SELECT
    country,
    population / NULLIF(area, 0) AS density
FROM countries;
```


#### IS NULL

IS NULL checks whether a column’s value is unknown (NULL), What NULL actually means

1. NULL ≠ empty string
2. NULL ≠ zero
3. NULL ≠ space
4. NULL means “unknown / not recorded”

Because NULL is unknown, it cannot be compared using = or !=.


#### IN

IN checks if a value matches any one value from a list.
```mysql[]
SELECT 
  id,
  email,
  city
FROM users
WHERE city IN ('Delhi', 'Mumbai');

```

#### BETWEEN

BETWEEN checks whether a value lies inside a range, including boundaries.
```mysql
SELECT
  id,
  email,
  signup_at_utc
FROM users
WHERE signup_at_utc BETWEEN '2025-12-01 00:00:00'
                        AND '2025-12-31 23:59:59';

```

#### LIKE

LIKE matches text patterns (useful for searching). Wildcards:

1. % = any number of characters (including 0)
2. _ = exactly one character

```mysql
SELECT 
  id,
  email
FROM users
WHERE email LIKE '%@tuf.com';

```
