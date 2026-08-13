---
tags:
  - sql
  - aggregate_fnctions
link: https://takeuforward.org/plus/sql-data-engineering-foundations/aggregation-and-analysis/highest-order-placing-customer?subject=sql-data-engineering-foundations
topics: "[[Aggregation and Analysis]]"
---


![[Pasted image 20260813104613.png]]


#### Problem

Find the `customer_number` who has placed the most orders.

---

## 1. `ORDER BY + LIMIT`  Best for this problem

Since the problem guarantees **exactly one customer has the most orders**:

```sql
SELECT customer_number
FROM Orders
GROUP BY customer_number
ORDER BY COUNT(*) DESC
LIMIT 1;
```

### Why `COUNT(*)`?

`order_number` is a **Primary Key / unique order ID**, so every row represents exactly one order.

Therefore:

```sql
COUNT(*)
```

is enough instead of:

```sql
COUNT(DISTINCT order_number)
```

---

## 2. Using a Subquery

First calculate the order count for each customer, then find the maximum:

```sql
SELECT customer_number
FROM Orders
GROUP BY customer_number
HAVING COUNT(*) = (
    SELECT MAX(order_count)
    FROM (
        SELECT customer_number, COUNT(*) AS order_count
        FROM Orders
        GROUP BY customer_number
    ) t
);
```

### Mental model

```text
Orders
   ↓
GROUP BY customer
   ↓
customer → order_count
   ↓
MAX(order_count)
   ↓
find customer with that count
```

### Key idea

You **cannot** do:

```sql
MAX(COUNT(*))
```

at the same query level.

Instead, use another query level:

```text
COUNT → subquery → MAX
```

---

## 3. Using a CTE

A CTE makes the same logic easier to read:

```sql
WITH customer_orders AS (
    SELECT
        customer_number,
        COUNT(*) AS order_count
    FROM Orders
    GROUP BY customer_number
)
SELECT customer_number
FROM customer_orders
WHERE order_count = (
    SELECT MAX(order_count)
    FROM customer_orders
);
```

### Mental model

```text
CTE:
customer → count
     ↓
MAX(count)
     ↓
find matching customer
```

---

## 4. Using a Window Function

Calculate the count and rank customers in one query:

```sql
SELECT customer_number
FROM (
    SELECT
        customer_number,
        COUNT(*) AS order_count,
        RANK() OVER (ORDER BY COUNT(*) DESC) AS rnk
    FROM Orders
    GROUP BY customer_number
) t
WHERE rnk = 1;
```

If exactly one winner is guaranteed, `ROW_NUMBER()` also works:

```sql
SELECT customer_number
FROM (
    SELECT
        customer_number,
        ROW_NUMBER() OVER (ORDER BY COUNT(*) DESC) AS rn
    FROM Orders
    GROUP BY customer_number
) t
WHERE rn = 1;
```

---

## 5. Original Approach — Why It Fails ❌

```sql
SELECT MAX(COUNT(DISTINCT order_number))
FROM Orders
GROUP BY customer_number;
```

### Problem

This tries to perform:

```text
COUNT → MAX
```

at the **same query level**.

SQL requires a separate query level:

```text
COUNT
  ↓
subquery / CTE
  ↓
MAX
```

---

## 6. Why `max_order` Doesn't Work ❌

```sql
SELECT MAX(...) AS max_order
FROM Orders
GROUP BY customer_number;

SELECT customer_number
FROM Orders
GROUP BY customer_number
HAVING COUNT(*) = max_order;
```

`max_order` is **not a variable**.

The result of one standalone `SELECT` is not automatically visible to another `SELECT`.

Use a:

- **Subquery**
    
- **CTE**
    
- **Window function**
    

instead.

---

## Quick Comparison

|Approach|Use when|
|---|---|
|`ORDER BY + LIMIT`|⭐ Simplest / best for this problem|
|Subquery|Need to explicitly compare against `MAX()`|
|CTE|Same as subquery, but cleaner/readable|
|Window function|Useful when ranking multiple groups|

## Core Pattern to Remember

```text
GROUP BY
   ↓
aggregate (COUNT)
   ↓
need another aggregate (MAX)?
   ↓
use another query level
   ↓
subquery / CTE
```

Or, when you only need the winner:

```text
GROUP BY → COUNT → ORDER BY DESC → LIMIT 1
```