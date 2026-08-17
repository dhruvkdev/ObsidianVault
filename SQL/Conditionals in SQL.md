CASE expressions is SQL’s way of writing if / else logic inside a query.

1. You give SQL multiple conditions.
2. SQL checks them top to bottom.
3. It returns the first matching result.
4. If nothing matches:
    1. Returns the **ELSE** value (if provided)
    2. Otherwise returns **NULL**

CASE is an expression, not a statement.

```mysql
CASE
  WHEN condition1 THEN value1
  WHEN condition2 THEN value2
  ELSE fallback_value
END
```

**Searched CASE vs Simple CASE**

|Type|What it matches|Needed for|Example|
|---|---|---|---|
|**Searched CASE**|Boolean conditions (`>`, `<`, `BETWEEN`, `IS NULL`, multiple rules)|Thresholds / ranges / validations|score < 40 , Fail  <br>score ≥ 40 , Pass|
|**Simple CASE**|Equality-style matching (`=` against fixed values)|Direct comparison / mapping|status = 'P' , Pending  <br>status = 'D' , Delivered|