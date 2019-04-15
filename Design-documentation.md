# Design documentation
The SDK validation tool performs a validation of different descriptors: function, test, service and project. Moreover, it validate correct construction of them in four leves: syntax, integrity, topology and custom rules.

## Function descriptor validation
### Syntax
It compares the function descriptor against the schema referenced in the descriptor. If all the fields are OK, it will pass the validation otherwise it will show an error. 
### Integrity
Check the following errors
* Connection_points section does not exist
* Virtual_unit section does not exist
* There are connection_points which are  undeclared but are used
* There are duplicated connection_points
* There are undefined connection_points (searching the difference between them)

Check the following warnings
* VDU image reference in the descriptor is not found/accesible
* There are unnused connection_points
### Topology

