# camel top source

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List top processors (source) in a running Camel integration

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel top source [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel top source
camel top source --limit=5
camel top source --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--filter-mean` | Filter processors that must be slower than the given time (ms) |  | long |
| `--json` | Output in JSON Format |  | boolean |
| `--limit` | Filter processors by limiting to the given number of rows |  | int |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel top](camel-jbang-top.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI