# camel cmd heap-histogram

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Display class-level heap memory usage in a running Camel integration

Guide: [Camel CLI - Diagnostics](../camel-jbang-diagnostics.md)

## Usage

```bash
camel cmd heap-histogram [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel cmd heap-histogram
camel cmd heap-histogram --sort instances
camel cmd heap-histogram --filter camel --top 30
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--filter` | Filter class names (use all to include all classes) | all | String |
| `--json` | Output in JSON Format |  | boolean |
| `--sort` | Sort by bytes, instances, or className | bytes | String |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `--top` | Show only the top N classes | 50 | int |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI