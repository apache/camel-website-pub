# camel generate wsdl

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List the services, ports and operations of a WSDL, or scaffold a cxf route in PAYLOAD mode

Guide: [Camel CLI - Generate Routes and Code](../camel-jbang-generate.md)

> **Note**
> This command is provided by the `generate` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add generate` adds it ahead of time.

## Usage

```bash
camel generate wsdl [options] <wsdl>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<wsdl>` _(required)_ | The WSDL: a file or a http(s) URL |

## Examples

```bash
camel generate wsdl orders.wsdl
camel generate wsdl orders.wsdl --json
camel generate wsdl orders.wsdl --route=consumer --output=orders.camel.yaml
camel generate wsdl orders.wsdl --samples --operation=getOrder
camel generate wsdl orders.wsdl --samples --output=samples
camel generate wsdl http://localhost:8080/orders?wsdl --route=producer --operation=getOrder
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--json` | Output the services, ports and operations in JSON Format, with the cxf endpoint options of each port |  | boolean |
| `--operation` | The operations to list or scaffold (use commas to separate them; default: all) |  | String |
| `--output` | The file to write the route to, or the directory to write the samples to (default: stdout) |  | String |
| `--port` | The port (its name), when the service has more than one |  | String |
| `--route` | Scaffold a YAML route (consumer or producer) instead of listing the WSDL |  | String |
| `--samples` | Write a sample request, response and faults of each operation, as XML and as JSON (the form of the xsdJson data format), and the request in a SOAP envelope with a curl command to send it |  | boolean |
| `--service` | The service (its name), when the WSDL has more than one |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel generate](camel-jbang-generate.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI