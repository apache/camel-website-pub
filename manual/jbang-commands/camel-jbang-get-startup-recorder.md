# camel get startup-recorder

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Display startup recording

Guide: [Camel CLI - Diagnostics](../camel-jbang-diagnostics.md)

## Usage

```bash
camel get startup-recorder [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get startup-recorder
camel get startup-recorder --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--json` | Output in JSON Format |  | boolean |
| `--sort` | Sort by duration, or type |  | String |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI