# Introduction
The validator implements four validation levels: syntax, integrity, topology and custom rules.
* **Syntax:** It consists in check if the descriptor follows correctly the descriptor. In other words, the tool will ensure there are not non allowed fields and the required fields are present.

* **Integrity:** Although the descriptors have all the necessary fields, it is possible that the values of them are wrong. For example, if one VNFD has the following section connection point (CP), the validator will not show syntax errors. However, it should rise the errors due to duplicate id. To support this type of errors it is used integrity validation.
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