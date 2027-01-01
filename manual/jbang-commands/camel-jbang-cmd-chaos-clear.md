# camel cmd chaos-clear

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Remove all chaos rules of running integrations (camel-chaos, for development only)

Guide: [Camel CLI - Chaos Commands](../camel-jbang-chaos.md)

## Usage

```bash
camel cmd chaos-clear [options] [<name>]
```

The rules stay in the report as removed; with --reset the report starts again (no rules, counts or verdict). Without a name it acts on every running integration that has chaos switched on.

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel cmd chaos-clear
camel cmd chaos-clear myApp
camel cmd chaos-clear myApp --reset
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--reset` | Also start a new report: the removed rules, the counts per route and the verdict are gone |  | boolean |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI