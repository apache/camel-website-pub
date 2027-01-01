# camel cmd chaos-explore-start

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Start a chaos exploration in a running integration: a time to try chaos rules in, that camel-chaos enforces

Guide: [Camel CLI - Chaos Commands](../camel-jbang-chaos.md)

## Usage

```bash
camel cmd chaos-explore-start [options] [<name>]
```

While the exploration runs, camel-chaos keeps its journal: the baseline (the counts per route before its first rule), the rules tried, and the experiments (camel cmd chaos-experiment). A rule ends at the deadline at the latest, and at the deadline the rules are removed and the exploration is finished, whatever happens. One exploration runs at a time. camel get chaos --report shows it.

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of the running Camel integration (must match one); without it, the only one running, or the only one with chaos switched on |

## Examples

```bash
camel cmd chaos-explore-start
camel cmd chaos-explore-start myApp --budget=30m --focus=orders
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--budget` | How long the exploration runs, between 10s and 2h | 10m | String |
| `--focus` | What the exploration is about, such as a route |  | String |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI