Please note: this diagram should not be interpreted as UML Class Diagram. It is loosely designed to contain entities and relationships. Do not read details from these diagrams, as they were not put in there. e.g.:
* specific datatypes: int vs long
* visibility of attributes
In the future, we should make both an Entity-Relationship and a Class Diagram out of this.

This shows the "normalized" version of the schema. We have not yet evaluated the performance if actually implemented like this. When designing the actual schema based on this rough draft, we should try to increase time efficiency. As a bonus, if space efficiency is also achieved, it is great. For example, resource types can be squeezed into a single field within Resource. OntologyClass definitions are held elsewhere anyways.

Other desired features:
* Think about the streaming learning use case. Which design would make it easier to update with new resources, new context statistics, new candidate mappings, etc.

![Draft Data Model](https://github.com/dbpedia-spotlight/main/blob/master/docs/DatabaseSchema.png)