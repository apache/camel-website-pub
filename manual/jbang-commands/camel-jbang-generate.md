# camel generate

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Generate source code

Guide: [Camel CLI - Generate Routes and Code](../camel-jbang-generate.md)

> **Note**
> This command is provided by the `generate` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add generate` adds it ahead of time.

## Usage

```bash
camel generate <subcommand>
```

## Subcommands

 
| Subcommand | Description |
| --- | --- |
| [rest](camel-jbang-generate-rest.md) | Generate REST DSL source code from OpenApi specification |
| [schema](camel-jbang-generate-schema.md) | Create a JSON schema for a given Camel component and Java Object |
| [wsdl](camel-jbang-generate-wsdl.md) | List the services, ports and operations of a WSDL, or scaffold a cxf route in PAYLOAD mode |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI