# camel get processor

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get status of Camel processors

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel get processor [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get processor
camel get processor --source
camel get processor --watch
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--description` | Include description in the ID column (if available) |  | boolean |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--filter` | Filter processors by id |  | String\[\] |
| `--filter-mean` | Filter processors that must be slower than the given time (ms) |  | long |
| `--group` | Filter processors by group |  | String\[\] |
| `--json` | Output in JSON Format |  | boolean |
| `--limit` | Filter routes by limiting to the given number of rows |  | int |
| `--mask` | Whether to mask endpoint URIs to avoid printing sensitive information such as password or access keys | true | boolean |
| `--note` | Include note in the ID column (if available) |  | boolean |
| `--remote` | Break down counters into remote/total pairs |  | boolean |
| `--running` | Only include running processors |  | boolean |
| `--show-group` | Include group column |  | boolean |
| `--sort` | Sort by pid or name | pid | String |
| `--source` | Prefer to display source filename/code instead of IDs |  | boolean |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI