# camel get route

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get status of Camel routes

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel get route [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get route
camel get route hello
camel get route --watch
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--checksum` | Include the checksum and revision of each route: the checksum is the same in every run while the route is not changed, and the revision counts the times a reload changed it |  | boolean |
| `--description` | Include description in the ID column (if available) |  | boolean |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--error` | Shows detailed information for routes that has error status |  | boolean |
| `--filter` | Filter routes by id, or url |  | String\[\] |
| `--filter-mean` | Filter routes that must be slower than the given time (ms) |  | long |
| `--group` | Filter routes by group |  | String\[\] |
| `--json` | Output in JSON Format |  | boolean |
| `--limit` | Filter routes by limiting to the given number of rows |  | int |
| `--mask` | Whether to mask endpoint URIs to avoid printing sensitive information such as password or access keys | true | boolean |
| `--note` | Include note in the ID column (if available) |  | boolean |
| `--remote` | Break down counters into remote/total pairs |  | boolean |
| `--running` | Only include running routes |  | boolean |
| `--short-uri` | List endpoint URI without query parameters (short) |  | boolean |
| `--show-group` | Include group column |  | boolean |
| `--sort` | Sort by pid, name or age | pid | String |
| `--source` | Prefer to display source filename/code instead of IDs |  | boolean |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `--wide-uri` | List endpoint URI in full details |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI