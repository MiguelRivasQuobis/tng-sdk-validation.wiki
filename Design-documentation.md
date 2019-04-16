# Design documentation
The SDK validation tool performs a validation of different descriptors: function, test, service and project. Moreover, it validate correct construction of them in four leves: syntax, integrity, topology and custom rules.
In all the cases, the syntax level is related with these schema descriptors, in other words, the syntax level will compare that the descriptor follows the structure of the schema. This schemas defines all the sections which must be contain in a particular descriptor, so when in this section it is refeared some particular section, that section should be explained in the schemas repository.

At the same time, the validation process doen not only rise errors, it will show warnings too, in that case the descriptor will be OK although that errors will appear.

## Function descriptor validation
### Syntax
It compares the function descriptor against the schema referenced in the descriptor. If all the fields are OK, it will pass the validation otherwise it will show an error. 

### Integrity

Check the following errors
* 'Virtual deployment unit' (VDU)/'cloudnative deployment unit' (CDU)  sections do not exist
* 'Connection points' (CP) section does not exist in some VDU or CDU
* There are CPs which are  undeclared but are used
* There are duplicated two (or more) CP with the same ID
  * The ID can be reused among several VDU or CDU, i.e. it is possible vdu1:example1 and vdu2:example1
* There are duplicated two (or more) CP with the same PORT

Check the following warnings
* VDU image reference in the descriptor is not found/accesible
* There are unnused connection_points

### Topology
Check the following errors
* There are isolated units (i.e. all their connection points are unnused)
* There are loops in the graph
* There are cycles in the graph
   * The cycles only can be detected in the case the topology are forming by virtual links. In other cases the detection of the cycles does not works due to the own nature of the virtual bridges which make connections between all the endpoints.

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
* Referenced 'virtual network function descriptors' (VNFDs) do not exist
* CP section is missing
* Section 'virtual links' or 'virtual Odd number of connection points in forwarding graphOdd number of connection points in forwarding graphbridges' is missing
* There are connection points in use which are not defined

The warnings which the validator considers are:
* There are unused connection points

### Topology
The errors which the validator considers are:
* Failed to build topology graph
  * The sdk-tool uses nx library to build the graph of the NSD service. If some error appeared during the validation, it would stop the proccess inmediately.
* Bad section forwarding graphs

The forwarding graph is a section which are not required, if the section exists there are some errors which could rise.
* Connection point in forwarding graph not defined
* Duplicate position index in forwarding graph
* Odd number of connection points in forwarding graph
* Invalid forwarding path (due to topology).
  * As in the case of the topology of the whole NSD, library nx is used, if some problem appeared, it would break the validation inmediately.
* Forwarding path contains a link between interfaces of the same VNF
* Forwarding path is disrupted
* Loops found in topology
* There are isolated VNFD (i.e. all connection points are unnused)

The warnings which the validator considers are:
* Topology graph is disconnected
* Cycles found in forwarding path
* There are unused vnfd connection points

## Project descriptors validation
Currently, this type of validation seems the **service validation**, if syntax level is chosen, the validator will validate only the NSD. If higher validation leves are chosen, as in the service case, the validate will be done in all descriptors. 