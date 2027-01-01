# camel get sanitizer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get the violations the exchange sanitizer reported in running integrations (camel-sanitizer)

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel get sanitizer [options] [<name>]
```

Lists the violations of the integrations that have camel-sanitizer switched on: the rule, the kind, the route, the step, the processor and the exchange (for rule R2 the processor is the class of the commit of the consumer). With --report it shows the report of each integration instead: the counts per rule and per kind, the commits followed, each violation with its threads and stacks, and the calls reported still pending (warnings).

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get sanitizer
camel get sanitizer myApp --report
camel get sanitizer --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--json` | Output in JSON Format |  | boolean |
| `--report` | Show the report: the counts per rule and per kind, the commits followed, each violation with its threads and stacks, and the still pending warnings |  | boolean |
| `--sort` | Sort by pid, name or age | pid | String |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI