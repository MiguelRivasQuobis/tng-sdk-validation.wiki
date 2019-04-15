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
Check the following errors
* There are isolated units (i.e. all their connection points are unnused)
* There are loops in the graph
* There are cycles in the graph
   - The cycles only can be detected in the case the topology are forming by virtual links. In other cases the detection of the cycles does not works due to the own nature of the virtual bridges which make connections between all the endpoints.

## Test descriptor validation
This validation is little different than in the rest of the descriptors because only has syntax, integrity. The syntax is the same as before. In the integrity validation
### Integrity
Check the following errors
* Missing if phases is missing
* If two (or more) phases have the same ID
* The steps section are missing

## Service descriptor validation
### Syntax
In the case of 