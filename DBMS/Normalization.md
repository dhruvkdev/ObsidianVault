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

