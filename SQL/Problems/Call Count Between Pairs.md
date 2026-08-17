---
title: Calls — Aggregate Calls Between Each Pair
tags:
  - sql
  - aggregate_fnctions
  - greatest
  - least
problem link: https://takeuforward.org/plus/sql-data-engineering-foundations/functions-math-and-conditional/call-count-between-pairs?subject=sql-data-engineering-foundations
---
## Problem

Given a `Calls` table:

|Column|Type|Description|
|---|---|---|
|`from_id`|`int`|Person who initiated the call|
|`to_id`|`int`|Person who received the call|
|`duration`|`int`|Call duration in seconds|

The table has **no primary key**, so duplicate call records are allowed.

There are **no self-calls**, meaning:

```sql
from_id != to_id
```

### Goal

For every pair of distinct people:

- Identify the pair as `(person1, person2)` where `person1 < person2`
- Count the total number of calls between them
- Calculate the total call duration
- Sort the result by `person1`, then `person2`
---

## Key Idea

A call between two people can appear in **either direction**.

For example:

```text
1 → 2
2 → 1
```

Both calls belong to the same pair:

```text
(1, 2)
```

Therefore, we need to **normalize the two IDs** so that the smaller ID is always `person1`.

### Normalize the pair

Use:

```sql
LEAST(from_id, to_id)
```

for `person1`, and:

```sql
GREATEST(from_id, to_id)
```

for `person2`.

Example:

|from_id|to_id|person1|person2|
|--:|--:|--:|--:|
|1|2|1|2|
|2|1|1|2|
|3|4|3|4|
|4|3|3|4|

This makes calls in both directions belong to the same group.

---

## Solution

```sql
SELECT
    LEAST(from_id, to_id) AS person1,
    GREATEST(from_id, to_id) AS person2,
    COUNT(*) AS call_count,
    SUM(duration) AS total_duration
FROM Calls
GROUP BY
    LEAST(from_id, to_id),
    GREATEST(from_id, to_id)
ORDER BY
    person1,
    person2;
```

---

## How It Works

### 1. Normalize the person pair

```sql
LEAST(from_id, to_id) AS person1
```

Returns the smaller ID.

```sql
GREATEST(from_id, to_id) AS person2
```

Returns the larger ID.

So:

```text
1 → 2  becomes  (1, 2)
2 → 1  becomes  (1, 2)
```

Both records can therefore be grouped together.

---

### 2. Count the calls

```sql
COUNT(*) AS call_count
```

Counts every call record in the group.

Because the table has no primary key, **duplicate records must be counted separately**.

For example:

```text
3 → 4  100
3 → 4  200
3 → 4  200
4 → 3  499
```

contains **4 calls**, so:

```text
call_count = 4
```

---

### 3. Calculate total duration

```sql
SUM(duration) AS total_duration
```

Adds the duration of every call in the pair.

For `(3, 4)`:

```text
100 + 200 + 200 + 499 = 999
```

Therefore:

```text
total_duration = 999
```

---

### 4. Group by the normalized pair

```sql
GROUP BY
    LEAST(from_id, to_id),
    GREATEST(from_id, to_id)
```

This is the most important part.

It ensures that:

```text
1 → 2
2 → 1
```

are treated as the same pair rather than two separate pairs.

---

### 5. Sort the output

```sql
ORDER BY person1, person2;
```

Produces ascending order:

```text
(1, 2)
(1, 3)
(3, 4)
```

---

## Example Walkthrough

Input:

```text
1 → 2  59
2 → 1  11
1 → 3  20
3 → 4  100
3 → 4  200
3 → 4  200
4 → 3  499
```

After normalizing the pairs:

```text
(1, 2)  59
(1, 2)  11
(1, 3)  20
(3, 4)  100
(3, 4)  200
(3, 4)  200
(3, 4)  499
```

After grouping:

|person1|person2|call_count|total_duration|
|--:|--:|--:|--:|
|1|2|2|70|
|1|3|1|20|
|3|4|4|999|

---

## Important SQL Concepts
[[Aggregation and Analysis]]
[[Functions (Math and Conditionals)]]

### `LEAST()`

Returns the smallest value:

```sql
LEAST(2, 1)
-- 1
```

### `GREATEST()`

Returns the largest value:

```sql
GREATEST(2, 1)
-- 2
```

Together:

```sql
LEAST(from_id, to_id)
GREATEST(from_id, to_id)
```

create a **canonical representation** of an unordered pair.

---

## Why Not Group by `from_id, to_id`?

This would be incorrect:

```sql
GROUP BY from_id, to_id
```

because:

```text
1 → 2
2 → 1
```

would create two different groups:

```text
(1, 2)
(2, 1)
```

But the problem considers them the **same pair of people**.

Using `LEAST()` and `GREATEST()` solves this:

```text
1 → 2  → (1, 2)
2 → 1  → (1, 2)
```

---

## Pattern to Remember

When a problem asks for aggregation between **two entities where direction does not matter**, normalize the pair:

```sql
LEAST(a, b)   -- smaller entity
GREATEST(a, b) -- larger entity
```

Then aggregate:

```sql
GROUP BY LEAST(a, b), GREATEST(a, b)
```

This pattern is useful for problems involving:

- Calls between users
    
- Friendships
    
- Transactions between accounts
    
- Messages between users
    
- Connections between nodes
    
- Matches between players
    

### Mental Model

Think of:

```text
A → B
B → A
```

as one **undirected relationship**:

```text
A — B
```

`LEAST()` + `GREATEST()` converts the relationship into a consistent form before grouping.