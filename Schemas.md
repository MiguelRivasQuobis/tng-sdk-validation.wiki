# Schemas
Every descriptor must follow a particular **schema**. All of the schemas can be found [here](https://github.com/sonata-nfv/tng-schema). If new types are included, they will be included in that folder.

The schemas works as base of the descriptors, they "marcan" the properties which the descriptor must contain. For example, the _id_ in a virtual network function.
```
id:
   description: "A VNF-unique id of the connection point. Can be used for references."
   type: "string"
```