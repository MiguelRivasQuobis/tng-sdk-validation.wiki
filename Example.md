# Example
## Project validation
In this example, it will be used the the **project** option of the `tng-sdk-validate` tool and the topology level. The validator can be applied to individual descriptors but, when `tng-sdk-validate --project <path/to/project_root>` is run, the tool will validate a complete project. The root must contain a `project.yml` file, which contains the path to every descriptor of the project (more information in [project manifest](https://github.com/sonata-nfv/tng-sdk-project/wiki/project-yml))

## Project examples
* [Examples of project](https://github.com/sonata-nfv/tng-schema/tree/master/package-specification/example-projects)

## Validator response
It is possible choose 
```
tng-sdk-validate -t --project 5gtango-ns-project-example/ 
```

The response will be
```
CLI input arguments: ['-t', '--project', '5gtango-ns-project-example/']
Printing all the arguments: Namespace(api=False, cfile=None, custom=False, dext=None, dpath=None, integrity=False, mode='stateless', nsd=None, nst=None, project_path='5gtango-ns-project-example/', rpd=None, service_address='127.0.0.1', service_port=5001, sla=None, syntax=False, topology=True, tstd=None, verbose=False, vnfd=None, workspace_path=None)

Project descriptor validation
Schema directory '/home/quobis/.tng-schema' found. We do not need to create it.
Replacing schema file '/home/quobis/.tng-schema/service-descriptor/nsd-schema.yml'
Replacing schema file '/home/quobis/.tng-schema/function-descriptor/vnfd-schema.yml'
Replacing schema file '/home/quobis/.tng-schema/test-descriptor/test-schema.yml'
Syntax, integrity and topology validation
2019-04-30 12:10:04 [INFO] [tngsdk.project.project] Loading project '5gtango-ns-project-example/project.yml'
2019-04-30 12:10:04 [INFO] [tngsdk.validation.validator] Validating project descriptors'5gtango-ns-project-example/'
2019-04-30 12:10:04 [INFO] [tngsdk.validation.validator] ... syntax: True, integrity: True, topology: True
2019-04-30 12:10:04 [INFO] [tngsdk.validation.validator] Validating service descriptor '5gtango-ns-project-example/Definitions/mynsd.yaml'
2019-04-30 12:10:04 [INFO] [tngsdk.validation.validator] ... syntax: True, integrity: True, topology: True
2019-04-30 12:10:04 [INFO] [tngsdk.validation.validator] Validating syntax of service descriptor'eu.5gtango.myns.0.1'
2019-04-30 12:10:04 [INFO] [tngsdk.validation.validator] Validating integrity of service descriptor 'eu.5gtango.myns.0.1'
2019-04-30 12:10:04 [INFO] [tngsdk.validation.validator] Validating function descriptor '5gtango-ns-project-example/Definitions/myvnfd.yaml'
2019-04-30 12:10:04 [INFO] [tngsdk.validation.validator] ... syntax: True, integrity: True, topology: True, custom: False
2019-04-30 12:10:04 [INFO] [tngsdk.validation.validator] Validating syntax of function descriptor 'eu.5gtango.myvnf.0.1'
2019-04-30 12:10:04 [INFO] [tngsdk.validation.validator] Validating integrity of function descriptor 'eu.5gtango.myvnf.0.1'
2019-04-30 12:10:04 [INFO] [tngsdk.validation.validator] Validating topology of function descriptor 'eu.5gtango.myvnf.0.1'
2019-04-30 12:10:04 [INFO] [tngsdk.validation.validator] Built topology graph of function descriptor'eu.5gtango.myvnf.0.1': [('input', 'vdu01'), ('output', 'vdu01'), ('mgmt', 'br-mgmt'), ('vdu01', 'br-mgmt')]
2019-04-30 12:10:04 [INFO] [tngsdk.validation.validator] Validating topology of service descriptor 'eu.5gtango.myns.0.1'
No errors found in the validation of the project descriptors

```
