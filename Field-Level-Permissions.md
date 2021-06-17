# Active Property Nodes

The relationship between a base node and its property nodes holds the active status of that property node.  

`(:BaseNode)-[:prop1 {active: true}]->(:Property {value: "some value"})`    

When active = true, the property node's value property is the current property of the base node.  

`(:BaseNode)-[:prop1 {active: false}]->(:Property {value: "old value"})`  

When active = false, the value is a historical value.    Instead of creating a relationship to the creator/deleter, we store the `:User.id` field in the base node. This ensures we don't have user nodes with large numbers of relationships.   A base node's property could be another base node.