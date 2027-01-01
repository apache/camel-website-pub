# camel get route-controller

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List status of route controller

Guide: [Camel CLI - Diagnostics](../camel-jbang-diagnostics.md)

## Usage

```bash
camel get route-controller [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get route-controller
camel get route-controller --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--depth` | Max depth of stack-trace | 1 | int |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--header` | Include controller configuration details | true | boolean |
| `--json` | Output in JSON Format |  | boolean |
| `--sort` | Sort by id, or state | id | String |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `--trace` | Include stack-traces in error messages | true | boolean |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI