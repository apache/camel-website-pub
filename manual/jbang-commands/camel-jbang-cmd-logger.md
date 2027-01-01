# camel cmd logger

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List or change logging levels

Guide: [Camel CLI - Logs, History and Tracing](../camel-jbang-tracing.md)

## Usage

```bash
camel cmd logger [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel cmd logger
camel cmd logger --json
camel cmd logger --logging-level=DEBUG --logger=org.apache.camel
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--json` | Output the logging levels in JSON Format |  | boolean |
| `--logger` | The logger name | root | String |
| `--logging-level` | To change logging level (ERROR, WARN, INFO, DEBUG, TRACE) |  | String |
| `--sort` | Sort by pid, name or age | pid | String |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI