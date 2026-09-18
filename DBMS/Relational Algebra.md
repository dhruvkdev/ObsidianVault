![[Pasted image 20260918124628.png]]

![[Pasted image 20260918124829.png]]

![[Pasted image 20260918132139.png]]

Relational algebra is a procedural query language that forms the mathematical foundation of relational databases and SQL. It takes one or two relations (tables) as input and produces a new relation as output.

Operations in relational algebra are categorized into **Fundamental (Basic) Operations** and **Derived (Extended) Operations**.

## 1. Fundamental Operations

These are the primitive operations from which all other operations can be derived.

### Select ($\sigma$)

Filters rows (tuples) from a relation that satisfy a specific given condition. It partitions the table horizontally.

- **Notation:** $\sigma_{p}(R)$
    
    - _p_ = propositional logic formula (condition)
        
    - _R_ = relation (table name)
        
- **Example:** $\sigma_{salary > 50000}(Employee)$
    
    - _Selects all employees whose salary is strictly greater than 50,000._
        

### Project ($\Pi$)

Extracts specific columns (attributes) from a relation, discarding the others. It partitions the table vertically and automatically removes duplicate rows.

- **Notation:** $\Pi_{A_1, A_2, ..., A_k}(R)$
    
    - _A_ = attribute names
        
- **Example:** $\Pi_{name, department}(Employee)$
    
    - _Outputs a table containing only the name and department columns._
        

### Union ($\cup$)

Combines all rows from two relations, removing duplicates. Both relations must be **union-compatible** (they must have the same number of columns, and corresponding columns must have matching data types).

- **Notation:** $R \cup S$
    
- **Example:** $\Pi_{name}(Borrower) \cup \Pi_{name}(Depositor)$
    
    - _Lists names of customers who are either borrowers, depositors, or both._
        

### Set Difference ($-$)

Finds rows that exist in one relation but not in the other. Relations must be union-compatible.

- **Notation:** $R - S$
    
- **Example:** $\Pi_{name}(Depositor) - \Pi_{name}(Borrower)$
    
    - _Lists customers who have a deposit account but do not have a loan._
        

### Cartesian Product ($\times$)

Combines information from two distinct relations by pairing every row of the first relation with every row of the second relation (cross join).

- **Notation:** $R \times S$
    
- **Example:** $Employee \times Department$
    
    - _If Employee has 10 rows and Department has 5 rows, the output will have 50 rows._
        

### Rename ($\rho$)

Renames the output relation or its attributes for easier reference, especially useful in complex queries or self-joins.

- **Notation:** $\rho_{x}(R)$ or $\rho_{x(A_1, A_2, ...)}(R)$
    
    - _x_ = new relation name
        
- **Example:** $\rho_{E}(Employee)$
    
    - _Renames the 'Employee' table to 'E' for the current query._
        

## 2. Derived Operations

These operations are built using combinations of the fundamental operations to make querying easier and more intuitive.

### Set Intersection ($\cap$)

Returns rows that are present in both relations. Relations must be union-compatible.

- **Notation:** $R \cap S$
    
- **Equivalence:** $R \cap S = R - (R - S)$
    
- **Example:** $\Pi_{name}(Borrower) \cap \Pi_{name}(Depositor)$
    
    - _Lists customers who are both borrowers and depositors._
        

### Natural Join ($\bowtie$)

Combines two relations based on columns with the **same name and domain**. It performs a Cartesian product, selects rows where the common attributes have equal values, and then removes the duplicate common columns.

- **Notation:** $R \bowtie S$
    
- **Example:** $Employee \bowtie Department$
    
    - _Joins both tables where the `Department_ID` (assuming it's the common column) matches._
        

### Theta Join ($\bowtie_{\theta}$)

A Cartesian product followed by a Selection operation. It combines tables based on a specified condition ($\theta$) rather than just equality of common columns.

- **Notation:** $R \bowtie_{\theta} S$
    
- **Equivalence:** $\sigma_{\theta}(R \times S)$
    
- **Example:** $Car \bowtie_{Car.price < Boat.price} Boat$
    

### Division ($\div$)

Used for queries that contain the keyword "every" or "all". It identifies rows in one relation ($R$) that match with all rows in another relation ($S$).

- **Notation:** $R \div S$
    
- **Example:** You have a table of `Students_and_Courses` ($R$) and a table of `Required_Core_Courses` ($S$).
    
    - $Students\_and\_Courses \div Required\_Core\_Courses$
        
    - _Returns the students who have taken **all** the required core courses._