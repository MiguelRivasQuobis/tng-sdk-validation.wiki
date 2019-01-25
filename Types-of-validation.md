The validator can perform different types of validation, project validation, service validation and function validation. Fundamentally, all the validations can be seen as a hierarchy in the next way. 
So, the poject descriptor validation implies the service validation and the service descriptor validation implies the function validation.

Dibujo de los 'diagramas'

Some of these types of validation must be chosen in order to run the validator, in other words, one of the next parameter is required: `--project`, `--service`, `--function`.
## Function descriptor validation
The function validation implies the lowest part of the hierarchy, the 'network function', they can be **virtual network function (VNF)** or **cloudnative network function (CNF)**. It is possible to validate a individual file or validate all the descriptors in a folder.

The syntax is the following.

`tng-sdk-validate --function path/to/function_folder --dext descriptor_extension`

In the case of individual validation the syntax does not change

`tng-sdk-validate --function path/to/function.yml --dext descriptor_extension`

## Project descriptor validation
If `--project` is used  all the descriptors will be validate, i.e. first of all the service descriptor
