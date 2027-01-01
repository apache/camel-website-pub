# camel cmd gc

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Trigger Java Memory Garbage Collector

Guide: [Camel CLI - Diagnostics](../camel-jbang-diagnostics.md)

## Usage

```bash
camel cmd gc [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration. (default selects all) |

## Examples

```bash
camel cmd gc
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI