Consider a relation R and two attributes A and B in R.
B is functionally dependent on A (denoted by A -> B ), if each value of A is associated with exactly one value in B in relation R.
![[Pasted image 20260912160737.png]]

In this example, AB -> C also holds.

In short, the relation should be one-to-one.

A functional dependency $\alpha  \space -> \beta$ always holds if $\alpha$ is the key in relation R, where $\alpha$ and $\beta$ are attributes or set of attributes of the relation R.

- A Functional dependency is a type of constraint that is a generalization of the notion of key.

## Closure of an Attribute

The **closure of an attribute set** $\alpha$, denoted by $\alpha^+$, is the set of **all attributes that can be functionally determined by $\alpha$** using a given set of functional dependencies (FDs).

In simple terms:

> $\alpha^+$ = all attributes that we can derive from $\alpha$ using the given FDs.

### Example

Consider:

R(A,B,C,D)R(A, B, C, D)

with functional dependencies:

A→BA $\rightarrow$ B

B→CB $\rightarrow$ C

C→DC $\rightarrow$ D

To find the closure of $A$:

1. Start with $A$:  
    $A^+ = \{A\}$
    
2. Since $A \rightarrow B$, add $B$:  
     $A^+ = \{A,B\}$
    
3. Since $B \rightarrow C$, add $C$:  
    $A^+ = \{A,B,C\}$
    
4. Since $C \rightarrow D$, add $D$:  
    $A^+ = \{A,B,C,D\}$
    

Therefore:

$\boxed{A^+ = \{A,B,C,D\}}$

Since $A^+$ contains **all attributes of R**, $A$ is a **superkey** of $R$.

## Armstrong's Axioms

**Armstrong's Axioms** are a set of inference rules used to derive new **functional dependencies (FDs)** from existing FDs.

There are **3 basic axioms**:

### 1. Reflexivity

If $\beta \subseteq \alpha$, then:

α→β

**Example:**  
$AB \rightarrow A$

### 2. Augmentation
If $A \rightarrow B$, then $AC \rightarrow BC$.

### 3. Transitivity
If $A \rightarrow B$ and $B \rightarrow C$, then $A \rightarrow C$.

### Derived Rules

Some useful rules derived from the above axioms:

- **Union:** If $A \rightarrow B$ and $A \rightarrow C$, then $A \rightarrow BC$.
- **Decomposition:** If $A \rightarrow BC$, then $A \rightarrow B$ and $A \rightarrow C$.
- **Pseudotransitivity:** If $A \rightarrow B$ and $BC \rightarrow D$, then $AC \rightarrow D$.

> **Key idea:** Armstrong's Axioms are **sound and complete**, meaning they can derive every FD that is logically implied by the given FDs.

#### Closure of a set of functional dependency
Using given set of FDs, find all the possible FDs of the relation.

![[Pasted image 20260912163428.png]]

![[Pasted image 20260912163506.png]]


### Finding Keys Using FDs.
Try to find an attribute or set of attributes, which can derive all the attributes.

![[Pasted image 20260917175505.png]]

#### Minimal Set:
Smallest set of Functional dependency such that it conveys the same information as the earlier set.