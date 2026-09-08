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
