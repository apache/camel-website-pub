# camel get health

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get health check status of running Camel integrations

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel get health [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get health
camel get health myApp --down
camel get health --watch
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--depth` | Max depth of stack-trace | 1 | int |
| `--down` | Show only checks which are DOWN |  | boolean |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--json` | Output in JSON Format |  | boolean |
| `--level` | Level of details: full, or default | default | String |
| `--live` | Show only liveness checks |  | boolean |
| `--ready` | Show only readiness checks |  | boolean |
| `--sort` | Sort by pid, name or age | pid | String |
| `--trace` | Include stack-traces in error messages | false | boolean |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI