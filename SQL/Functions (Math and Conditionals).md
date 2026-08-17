#### ROUND()

ROUND(number, decimals) rounds a number to the given decimal places. If decimals are not given, it rounds to the nearest integer.

```mysql
SELECT
    id,
    name,
    fee_paid,
    ROUND(fee_paid, 0) AS fee_rupees,
    ROUND(fee_paid, 2) AS fee_2dp
FROM students
ORDER BY id;

```
Standard rounding rules:

1. 0.5 and above => rounds up
2. < 0.5 => rounds down

#### ABS()

ABS(number) returns the absolute value (distance from zero). So negative becomes positive, positive stays positive and NULL stays NULL.
```mysql
SELECT 
  id, 
  name, 
  score_change, 
  ABS(score_change) AS abs_score_change
FROM students
ORDER BY id;

```

#### GREATEST() and LEAST()

GREATEST(a, b, ...) returns the largest value from the given list.

LEAST(a, b, ...) returns the smallest value from the given list.
```mysql
SELECT
  id,
  name,
  test1,
  test2,
  test3,
  GREATEST(test1, test2, test3) AS GREATEST_score,
  LEAST(test1, test2, test3)    AS LEAST_score
FROM students
ORDER BY id;

```
**Note:** If any test column is NULL, result becomes NULL.

#### IF NULL ()

IF NULL() is a function that checks a value, and:

1. if the value is NOT NULL, it returns the value
2. if the value is NULL, it returns the replacement/default you provide
3. IFNULL(expression/value, replacement_value) only, accepts 2 arguments
```mysql
SELECT 
  id,
  name,
  IFNULL(phone, 'Not Provided') AS phone_status
FROM students;
```
**Note:** IFNULL() only replaces NULL values, not empty strings (''). In the students table:

1. phone is NULL for Aisha, Neha, Sana, Deepak, IFNULL() works here
2. phone is an empty string ('') for Rohan, Imran, Tanya, IFNULL() will NOT replace these

This happens because:

1. NULL means missing / unknown data
2. '' means data exists but is empty

If you want to handle both NULL and empty strings, you must first convert empty strings to NULL using NULLIF().
```mysql
SELECT 
  id,
  name,
  phone,
  IFNULL(NULLIF(phone, ''), 'Not Provided') AS final_phone
FROM students;

```

#### COALESCE ()

COALESCE(value, replacement) returns the first non-NULL value from the list. So if value is NULL, it returns replacement.
```mysql
CREATE TABLE coalesce_demo (
  id INT PRIMARY KEY,
  primary_email   VARCHAR(80),
  work_email      VARCHAR(80),
  personal_email  VARCHAR(80),
  hours_logged    DECIMAL(10,2),
  default_hours   DECIMAL(10,2)
);

INSERT INTO coalesce_demo VALUES
(1, 'aisha@company.com', NULL,              'aisha@gmail.com',  5.0,  0.0),
(2, NULL,               'rohan@company.com',NULL,               NULL, 0.0),
(3, NULL,               NULL,               'meera@yahoo.com',  2.5,  0.0),
(4, NULL,               NULL,               NULL,              NULL, 0.0),
(5, '',                 NULL,               'raj@gmail.com',   5.0,  0.0);
```

**Scenario 1:**  
Basic COALESCE to Get First Non-NULL Email
```mysql
SELECT id, 
       COALESCE(primary_email, work_email, personal_email) AS contact_email
FROM coalesce_demo;
```
1. COALESCE() returns the first non-NULL value in the list.
2. For id = 4, all email columns are NULL, so the result is NULL.
3. For id = 5, primary_email is an empty string (not NULL), so it is returned as-is.

**Scenario 2:**  
COALESCE with Default Email
```mysql
SELECT id, 
       COALESCE(primary_email, work_email, personal_email, 'hello@tuf') AS contact_email
FROM coalesce_demo;
```
1. Added a default 'hello@tuf' if all email columns are NULL.
2. For id = 4, all email columns are NULL, so the default is returned.
3. The empty string in id = 5 is still returned as-is, because COALESCE treats empty strings as valid values.

**Scenario 3:**  
COALESCE with NULLIF and TRIM
```mysql
SELECT id, 
       COALESCE(NULLIF(TRIM(primary_email),''), work_email, personal_email) AS contact_email
FROM coalesce_demo;
```
1. TRIM(primary_email) removes any leading/trailing spaces.
2. NULLIF(..., '') converts empty strings to NULL, so COALESCE can skip them.
3. This ensures id = 5 correctly ignores the empty primary_email and uses personal_email.
4. If all emails are NULL (like id = 4), the result is NULL.

#### IS NULL vs. IS NOT NULL vs. IFNULL() vs. COALESCE()

|Concept|Definition|Used in|MySQL Syntax|PostgreSQL Syntax|
|---|---|---|---|---|
|**IS NULL**|Checks whether a column value is actually NULL (missing)|WHERE (to filter rows)|col IS NULL|col IS NULL|
|**IS NOT NULL**|Checks whether a column value is present (not NULL)|WHERE (to filter rows)|col IS NOT NULL|col IS NOT NULL|
|**IFNULL()**|Replaces NULL with a given value (does not filter rows)|SELECT (to clean output)|IFNULL(col, value)|✖ Not available|
|**COALESCE()**|PostgreSQL equivalent of IFNULL (returns first non-NULL)|SELECT (to clean output)|COALESCE(col, value)|COALESCE(col, value)|
|**Common mistake**|= NULL does not work because NULL is not a normal value|-|✖ col = NULL|✖ col = NULL|
