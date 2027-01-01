# camel top context

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Top status of Camel integrations

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel top context [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel top context
camel top context --watch
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--json` | Output in JSON Format |  | boolean |
| `--sort` | Sort by pid, name, mem, or age | mem | String |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel top](camel-jbang-top.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI