# camel get consumer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get status of Camel consumers

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel get consumer [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get consumer
camel get consumer --scheduled
camel get consumer --watch
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--filter` | Filter consumers by URI |  | String |
| `--json` | Output in JSON Format |  | boolean |
| `--limit` | Filter consumers by limiting to the given number of rows |  | int |
| `--mask` | Whether to mask endpoint URIs to avoid printing sensitive information such as password or access keys | true | boolean |
| `--scheduled` | Filter consumer to only show scheduled based consumers |  | boolean |
| `--short-uri` | List endpoint URI without query parameters (short) |  | boolean |
| `--sort` | Sort by pid, name or age | pid | String |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `--wide-uri` | List endpoint URI in full details |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI