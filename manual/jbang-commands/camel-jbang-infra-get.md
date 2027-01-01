# camel infra get

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Displays running service(s) information

Guide: [Camel CLI - Dev Services](../camel-jbang-dev-services.md)

## Usage

```bash
camel infra get [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running service(s) |

## Examples

```bash
camel infra get kafka
camel infra get kafka --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--json` | Output in JSON Format |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel infra](camel-jbang-infra.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI