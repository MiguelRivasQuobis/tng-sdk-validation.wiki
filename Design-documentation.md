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
The service descriptors are related with the function descriptor, in some way, NSD descriptors "contains", the entities defined by the function descriptors, so when the integrity and topology validation is invoked, it is necessary to make the same validation in the function descriptors and, only in the case all descriptors are OK, the validation will pass, otherwise some error will be shown.
### Syntax
If syntax validation is invoked, only the NSD descriptor will be checked. As in the previous cases, syntax validation only compare a particular schema with the NSD descriptor searching differences in the structure or in the parameters of the descriptor.
### Integrity
The errors which the validator considers are:
* Referenced function does not exist
* Invalid function
* Bad secction connection_points
* Bad section virtual links
* Use of undeclared connection point
* There are undeclared connection points
* There are undefined connection points

The warnings which the validator considers are:
* There are unused connection points

### Topology
The errors which the validator considers are:
* Failed to build topology graph
* Bad section forwarding graphs
* Connection point in forwarding graph not defined
* Duplicate position index in forwarding graph
* Odd number of connection points in forwarding graph
* Invalid forwarding path (due to topology)
* Forwarding path contains a link between interfaces of the same VNF
* Forwarding path is disrupted
* Loops found in topology
* There are disconnected vnfd (i.e. all connection points are unnused)

The warnings which the validator considers are:
* Topology graph is disconnected
* Cycles found in forwarding path
* There are unused vnfd connection points

## Project descriptors validation
Currently, this type of validation seems the **service validation**, if syntax level is chosen, the validator will validate only the NSD. If higher validation leves are chosen, as in the service case, the validate will be done in all descriptors. 