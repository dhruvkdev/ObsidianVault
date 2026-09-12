The relational model uses a collection of tables to represent both data and the relationships among those data.

***Relation***: The main construct for representing the data in the relational model is a relation or a table.
***Attribute / Field***: Attributes are used to describe relations OR columns of the relation is called attribute.
***Tuple / Record***: A row in a relation.
***Instance***: Snapshot of the data in the database at a given instant in time.
***Database Schema***: Logical design of database.
```
Relation_name(attribute1, attribute2, ...)
```
***Domain***: A unique set of values permitted for an attribute.
***Domain Constraint***: Specifies an important condition that we want each instance of relation to satisfy.
***Degree or Arity***: Number of attributes in relation.
***Cardinality***: Number of rows in relation.
`NULL`: It is a representation of no value.
***Keys***: An attribute or set of attributes whose values can uniquely identify a tuple in a relation.

## Types of Keys:
1) Super Key: All possible keys of a relation.
2) Candidate Key: A key whose proper subset is not a key.
3) Primary Key: Chosen candidate key for implementation.
4) Alternate Key: All candidate keys apart from primary key.
5) Foreign Key: It follows the referential integrity constraint.

***Referential Integrity***: We wish to ensure that a value that appears in one relation for the given set of attributes also appears for a certain set of attributes in another relation. This condition is called referential integrity.

Foreign key of one relation must be the primary key of another.
Foreign key can be NULL.

