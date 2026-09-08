##### The Entity Relationship Model
The entity-relationship (E-R) data model consists of a collection of basic objects, called entities, and of relationships among these objects.

##### Entity
Object in real world that is distinguishable from another object.

_Entity Set_: The collection of similar entities is called entity-set.
_Attribute_: An entity is described using set of attributes.
_Domain_: A unique set of values permitted for an attribute.
_Relationship_: An association among two or more entities.
_Relationship Set_: A set of similar relationships.
_Key_: An attribute or set of attributes whose value can uniquely identify an entity in a set.

### ER Diagrams
1) Entity set: Shown with a rectangle.
2) Relationship set: Shown with a diamond.
3) Attributes: Shown with an oval.

##### Types of relationships:
1) Unary: Relationship between entities of same entity set.
2) Binary: Relationship between entities of 2 entity-sets.
3) Ternary: Relationship between entities of 3 entity-sets.
![[Pasted image 20260908164020.png]]

![[Pasted image 20260908164114.png]]

###### Descriptive Attributes
Attributes of the relationships.
e.g. In the binary relationship, a teacher might be teaching a particular course since last 5 years. Now, this data should be a attribute of the relationship teaches.

![[Pasted image 20260908164452.png]]


## Mapping Cardinality
The maximum number of relationship instances in which an entity can participate.
1) One to One
2) One to Many
3) Many to One
4) Many to Many

## Participation Constraints
Specifies the presence of an entity when it is related to another entity in a relationship type.

*2 Types:*
1) Total Participation
2) Partial Participation
![[Pasted image 20260908165215.png]]

Double line for total participation and single line for partial participation.

## Weak vs Strong Entities
A weak entity is an entity that cannot be uniquely identified by its attributes alone.

- Weak entity set is represented by double rectangle.

## Extended E-R Features
- Specialization
- Generalization
- Higher and lower level entity sets
- Attribute inheritance
- Aggregation

### Specialization
The process of designating subgroupings within an entity set is called specialization.
![[Pasted image 20260908171033.png]]

This can be of 2 types:
1) Disjoint : Entities in all the specializations will be mutually exclusive.
2) Overlapping

In the above exxample:
person is a high level entity set.
employee and customer are low level entity set.

_Total generalization or specialization_: Each higher level entity must belong to a lower level entity set.
_Partial generalization or specialization_: Some higher level entity may not belong to any lower level entity set.

## Aggregation
Relationship-set participating in relationship then aggregation is used.
![[Pasted image 20260908171823.png]]

![[Pasted image 20260908171843.png]]
This is a redundant relationship, hence this is incorrect.

![[Pasted image 20260908171916.png]]

## Types of Attributes:
1) Single valued vs Multivalued Attributes
2) Simple vs Composite Attributes
3) Given vs Derived Attributes
4) Prime vs Non-prime Attributes
![[Pasted image 20260908172152.png]]


**Simple Attributes**: cannot be further decomposed.
**Composite Attributes**: can be decomposed to smaller other attributes.

**Derived Attributes**: Can be derived from a given attribute.

![[Pasted image 20260908172502.png]]


**Prime Attribute**: Part of key.
**Non Prime Attribute**: Not a part of key.

![[Pasted image 20260908172624.png]]

Prime attributes can be shown with an underline.



