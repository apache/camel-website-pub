# camel get about

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get what an integration does and what has happened: its purpose, what comes in, its routes, what goes out, and the last minutes

Guide: [Camel CLI - Diagnostics](../camel-jbang-diagnostics.md)

## Usage

```bash
camel get about [options] [<name>]
```

The purpose is the comment at the top of the main source file, else the descriptions of the routes. The last minutes come from the timeline the integration records (the timeline dev console, on in profile dev).

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get about
camel get about myapp --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--json` | Output in JSON Format |  | boolean |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI