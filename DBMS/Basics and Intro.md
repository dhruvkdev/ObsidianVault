**Data** : Facts that can be recorded. Text, number, videos, speech, images, audio
**Database**: Collection of related data that represent some real world entities.
**Information**: meaningful/processed data.
**DBMS**: Used to manage large amount of data. Eliminated redundancy and inconsistency.

**Relation** : 
****

### DBMS
A database management system is a collection of interrelated data and a set of program to access those data.

***Goal of DBMS***
1) Providing a way to store and retrieve database information that is both convenient and efficient.
2) Ensuring the safety of the information

## Disadvantages of File System
1) Data redundancy and inconsistency.
2) Difficulty in accessing the data.
3) Data isolation
4) Integrity problems (Applying constraints)
5) Atomicity problem
6) Concurrent access problems
7) Security problems

## Instance and schema
The collection of information stored in the database at a particular moment is called the instance of the database.
The overall design of the database is called the schema of the database.


## Database Languages
##### 1) Data definition language (DDL)
changes the schema
##### 2) Data manipulation language (DML)
changes the value/instance of the database

-> Procedural DML: requires a user to specify what data is needed and how to get that data.
-> Non procedural (Declarative) DML: requires a user to  specify what data is required without specifying how to get that data. e.g.: SQL

| **Sublanguage** | **Full Name**                    | **Purpose**                                                                                                                                     | **Key Commands**                                                            |
| --------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| **DDL**         | **Data Definition Language**     | Defines and modifies the **schema/structure** of database objects (tables, views, indexes). Changes auto-commit and update the Data Dictionary. | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`                             |
| **DML**         | **Data Manipulation Language**   | Queries and modifies the actual **tuples (data rows)** stored inside tables.                                                                    | `SELECT` (often also grouped as DQL), `INSERT`, `UPDATE`, `DELETE`, `MERGE` |
| **DCL**         | **Data Control Language**        | Manages **security, permissions, and access control** for database users and roles.                                                             | `GRANT`, `REVOKE`                                                           |
| **TCL**         | **Transaction Control Language** | Manages **transactions** (logical units of DML work) to preserve ACID properties and allow recovery from errors.                                | `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `SET TRANSACTION`                        |

---
Q) Why is join given more priority than others:
Ans: `JOIN` is given top priority in a DBMS for two distinct reasons: **logically**, the database must combine normalized tables first so that columns from different tables exist in a single working set; **physically**, `JOIN` is the most computationally expensive operation in a database, making it the primary target for the **Query Optimizer**.

---
## Database Users and Admins
1) naive users
2) application programmers
3) sophisticated users
4) specialized users
5) database administrators

## Views of data
1) Physical Level
2) Logical Level
3) View Level
>[!summary] Definition 
>A **View** is a virtual table created by a SQL query operating on one or more base tables. It does not store data physically—only the query definition is saved in the data dictionary. Data is generated dynamically every time the view is accessed.

## Database System Structure
The functional components of database system
1) Storage manager
2) Query processor components
![[Pasted image 20260904122526.png]]

# Data Models

> **Definition:**  
> A **data model** is a collection of conceptual tools used to describe:
> 
> - Data and its structure
> - Relationships between data
> - Data semantics (meaning of the data)
> - Consistency constraints (rules that data must follow)

## Types of Data Models

The two data models covered in our syllabus are:

1. **Entity-Relationship (E-R) Model**
    
    - Represents data using **entities**, **attributes**, and **relationships**.
    - Mainly used for **database design and conceptual modeling**.
2. **Relational Model**
    
    - Represents data in the form of **relations (tables)**.
    - Uses **rows (tuples)** and **columns (attributes)** to organize data.
    - Forms the foundation of most **relational database management systems (RDBMS)**.

## Quick Comparison

|Model|Main Representation|Primary Use|
|---|---|---|
|**E-R Model**|Entities, attributes, relationships|Database design|
|**Relational Model**|Tables, rows, columns|Storing and manipulating data|

### Key Idea

**Data Model → Describes how data is structured, related, understood, and constrained.**

## Database Design
1) Requirement Analysis
2) Conceptual Database design
3) Schema Refinement
4) Logical Database design
5) Physical Database design
6) Security design


### Strong and Weak Entity
- **Strong Entity (Regular Entity):** An entity that exists **independently** of any other entity in the schema and possesses its own **Primary Key** that uniquely identifies every instance.
    
    - _Examples:_ `Customer`, `Employee`, `Building`, `Bank`.
        
- **Weak Entity:** An entity that **cannot be uniquely identified** by its own attributes alone and is **existence-dependent** on a parent strong entity (called the **Owner** or **Identifying Entity**). If the owner entity is deleted, all of its associated weak entities are automatically deleted as well.
    
    - _Examples:_ A `Dependent` of an `Employee` (a company only tracks a family member as long as that employee works there), a `Room` inside a `Building` (Room `101` exists in multiple buildings), or a `Loan` installment tied to a `Customer`.
