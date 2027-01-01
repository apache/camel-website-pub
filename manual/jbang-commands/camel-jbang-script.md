# camel script

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Run Camel integration as shell script for terminal scripting

Guide: [Camel CLI - Development Tools](../camel-jbang-devtools.md)

## Usage

```bash
camel script [options] <file>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<file>` _(required)_ | Name of file |

## Examples

```bash
camel script hello.java
camel script hello.java --max-messages=10
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--logging` | Can be used to turn on logging (logs to file in <user home>/.camel directory) | false | boolean |
| `--logging-level` | Logging level (ERROR, WARN, INFO, DEBUG, TRACE) | info | String |
| `--max-idle-seconds` | For how long time in seconds Camel can be idle before stopping | 1 | int |
| `--max-messages` | Max number of messages to process before stopping | 0 | int |
| `--max-seconds` | Max seconds to run before stopping | 0 | int |
| `--prop,--property` | Additional properties (override existing) |  | String\[\] |
| `--properties` | Load properties file for route placeholders (ex. /path/to/file.properties |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI