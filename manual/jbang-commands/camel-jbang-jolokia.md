# camel jolokia

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Attach Jolokia JVM Agent to a running Camel integration

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel jolokia [options] <name>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` _(required)_ | Name or pid of running Camel integration |

## Examples

```bash
camel jolokia myApp
camel jolokia myApp --stop
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--port` | To use a specific port number when attaching Jolokia JVM Agent (default a free port is found in range 8778-9999) |  | int |
| `--stop` | Stops the Jolokia JVM Agent in the running Camel integration |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI