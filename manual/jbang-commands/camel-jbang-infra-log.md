# camel infra log

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Displays external service logs

Guide: [Camel CLI - Dev Services](../camel-jbang-dev-services.md)

## Usage

```bash
camel infra log [options] [<serviceName>...]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<serviceName>` | Service name |

## Examples

```bash
camel infra log
camel infra log kafka
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--follow` | Keep following and outputting new log lines (press enter to exit). Without an interactive terminal the default is false, unless --duration is given. | true | boolean |
| `--json` | Output in JSON Format |  | boolean |
| `--lines` | The number of lines from the end of the log to use as starting offset | 50 | int |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel infra](camel-jbang-infra.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI