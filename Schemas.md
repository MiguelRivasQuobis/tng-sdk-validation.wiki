# Schemas
Every descriptor must follow a particular **schema**. All of the schemas can be found [here](https://github.com/sonata-nfv/tng-schema). If new types are included, they will be included in that folder.

The schemas works as base of the descriptors, they restrict the fields which the descriptor must contain. The library jsonschema is used to validate the correct form of the descriptors.
```
jsonschema.validate(descriptor, schema)

#As it was said before, the descriptors are in YAML format but, in the validator, they are parsed with the library **jsonschema**. It is possible because JSON is a subset of YAML.
```