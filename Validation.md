# Levels of validation
The validator implements four validation levels: syntax, integrity, topology and custom rules.
* **Syntax:** It consists in check if the descriptor follows correctly the descriptor. In other words, the tool will ensure there are not non allowed fields and the required fields are present. 

* **Integrity:** Although the descriptors have all the necessary fields, it is possible that the values of them are wrong. For example, if one VNFD has the following section connection point (CP), the validator will not show syntax errors. However, it should rise the errors due to duplicate id.
```
connection_points:
  - id: "mgmt"
    interface: "ipv4"
    type: "management"
  - id: "mgmt"
    interface: "ipv4"
    type: "management"
  - id: "output"
    interface: "ipv4"
    type: "external"
```
Integrity validation supports the user to detect errors in the values of the field content of the descriptor.

* **Topology**: VNFD and NSD form networks which can have problems like loops, cycles, bottle-necks... Topology validation tries to detect the errors related with the structure of the network.

* **Custom rules**: With the custom rules, the user can create requirements which must be acomplished by the descriptors. For example, memory, badwidth, number of CPUs...

# Types of validation
## Funtion Validation
## Service validation
## Test validation
## Project validation