Normalization is the process of minimizing redundancy from the relation or set of relations.

Redundancy in relation may cause insertion, deletion and update anomalies.

- Delete Anomaly
- Insert Anomaly
- Update Anomaly

Normalization is the process of grouping attributes into well structured relations that contain minimum redundancy.
It focuses on characteristics of specific entities.


- One relation should have one theme.

![[Pasted image 20260917183048.png]]


## 1NF
A relation R is said to be in 1 normal form if there is no any multivalued attribute in R.
### The Problem: Multi-Valued Attributes

In the unnormalized example shown in `image_6eb4c8.jpg`, the `Course` column contains multiple comma-separated values for a single student record.

|**Roll_No**|**Name**|**Course**|
|---|---|---|
|1|Rencho|OS, COA, DS, Algo, DBMS|
|2|Farhan|Algo, COA|
|3|Raju|OS|

**Flawed Workaround:** Attempting to solve this by creating multiple distinct columns for each possible course (e.g., `Co1`, `Co2`, `Co3`) is highly inefficient. This approach creates "so many NULL values, which will lead to space wastage" because most records will not fill every available course column.

### The Correct Solution: Table Decomposition

To correctly implement 1NF, as detailed in `image_6eb182.jpg`, you must extract the multi-valued attribute into a separate table. The two tables are then linked using a Primary Key (P.K.) and Foreign Key (F.K.) relationship.

**Table 1: Student Details**

Retains the core entity information. `Roll_No` serves as the Primary Key.

|**Roll_No (P.K.)**|**Name**|
|---|---|
|1|Rencho|
|2|Farhan|
|3|Raju|

**Table 2: Course Mapping**

The multi-valued attribute (`Course`) is isolated here. It is paired with `Roll_No`, which acts as a Foreign Key referencing the Student table. Every individual course enrollment gets its own dedicated row, eliminating multi-valued cells entirely.

| **Roll_No (F.K.)** | **Course** |
| ------------------ | ---------- |
| 1                  | COA        |
| 1                  | OS         |
| 1                  | DS         |
| 1                  | Algo       |
| 1                  | DBMS       |
| 2                  | Algo       |
| 2                  | COA        |
| 3                  | OS         |

## Partial Dependency
![[Pasted image 20260917184617.png]]

If subset of the candidate key derives some non prime attributes then there is a partial dependency.

## 2NF

![[Pasted image 20260917184856.png]]

![[Pasted image 20260917185008.png]]

## Second Normal Form (2NF)

A database table is in Second Normal Form (2NF) if it satisfies two strict conditions:

1. It is already in **First Normal Form (1NF)**.
    
2. It contains no **partial dependencies**.
    

### The Problem: Partial Dependency

A partial dependency can only occur in tables with a **composite primary key** (a primary key made of two or more columns). It happens when a non-key attribute depends on only a _fraction_ of that composite key, rather than the entire key. This results in data redundancy and update anomalies.

**Example (Violating 2NF):**

Consider a table tracking items purchased within specific orders. The composite Primary Key is `Order_ID` + `Product_ID`.

|**Order_ID (P.K.)**|**Product_ID (P.K.)**|**Product_Name**|**Quantity**|
|---|---|---|---|
|101|P01|Laptop|2|
|101|P02|Mouse|1|
|102|P01|Laptop|5|

- **The Flaw:** `Quantity` correctly depends on both the Order and the Product (the full composite key). However, `Product_Name` depends _only_ on the `Product_ID`. Repeating "Laptop" every time `P01` is ordered wastes space and risks data inconsistency if the product name ever changes.
    

### The Correct Solution: Table Decomposition

To achieve 2NF, you must extract the partially dependent attributes into a new table alongside the specific part of the primary key they actually depend on.

**Table 1: Order Details**

This table retains the composite key and any attributes that depend on the _entire_ key (`Quantity`).

|**Order_ID (P.K.)**|**Product_ID (P.K.)**|**Quantity**|
|---|---|---|
|101|P01|2|
|101|P02|1|
|102|P01|5|

**Table 2: Products**

This new table isolates the partial dependency, promoting `Product_ID` to be its sole Primary Key.

| **Product_ID (P.K.)** | **Product_Name** |
| --------------------- | ---------------- |
| P01                   | Laptop           |
| P02                   | Mouse            |

## 3NF
A relation R is said to be in 3NF if it is already in 2NF and there is no any non prime attribute in R which is transitively dependent on the key of R.
![[Pasted image 20260917190119.png]]

## BCNF (Boyce Codd Normal Form)
A relation R is said to be in BCNF if it is already in 3NF, and every functional dependency $\alpha \rightarrow \beta$, $\alpha$ should be super key in R.
![[Pasted image 20260917191014.png]]

![[Pasted image 20260917191040.png]]

![[Pasted image 20260917191107.png]]

