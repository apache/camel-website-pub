# camel get metric

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get metrics (micrometer) of running Camel integrations

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel get metric [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get metric
camel get metric --filter=timer*
camel get metric --watch
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--all` | Whether to show all metrics (also unused with counter being 0) | false | boolean |
| `--custom` | Only show custom metrics | false | boolean |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--filter` | Filter metric by type, name or tags |  | String |
| `--json` | Output in JSON Format |  | boolean |
| `--sort` | Sort by pid, name or age | pid | String |
| `--tags` | Show metric tags | false | boolean |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI