# camel get group

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get status of Camel route groups

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel get group [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get route-group
camel get route-group --watch
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--filter` | Filter groups by name |  | String\[\] |
| `--filter-mean` | Filter groups that must be slower than the given time (ms) |  | long |
| `--json` | Output in JSON Format |  | boolean |
| `--limit` | Filter groups by limiting to the given number of rows |  | int |
| `--running` | Only include running groups |  | boolean |
| `--sort` | Sort by pid, name, age or group | pid | String |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI