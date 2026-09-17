## Cartesian Product vs Natural Join
![[Pasted image 20260917192309.png]]

## Lossy Decomposition
The decomposition of relation R into R1, R2, R3, ..., Rn is lossy when the join of R1, R2, ..., Rn does not produce the same relation as in R.

![[Pasted image 20260917192755.png]]

Up to 3NF, all decompositions are lossless.
BCNF may give lossy decomposition.

If BCNF decomposition is giving the lossy decomposition, then we do not decompose further.


### Dependency preserving Decomposition
A decomposition D = {R1, R2, ..., Rn} of R is dependency preserving with respect to a set F of functional dependency if $$(F_1 \cup F_2 \cup \dots \cup F_n)^+ = F^+$$
![[Pasted image 20260917193539.png]]



