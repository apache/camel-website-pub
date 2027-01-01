# camel get chaos

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get the chaos rules of running integrations, or their report (camel-chaos)

Guide: [Camel CLI - Chaos Commands](../camel-jbang-chaos.md)

## Usage

```bash
camel get chaos [options] [<name>]
```

Lists the current rules of the integrations that have camel-chaos switched on: id, version, state, matches, the faults that fired, the observed rate, when a rule last fired, the effect of its faults on the exchanges, and the rule with what it does in plain words. With --report it shows the report instead: the verdict, the seed, all rules (also the removed and replaced versions), the counts per route, the recent faults and the reasons of a FAIL.

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get chaos
camel get chaos myApp --report
camel get chaos myApp --report --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--json` | Output in JSON Format |  | boolean |
| `--report` | Show the report: verdict, seed, all rules, the counts per route, the recent faults |  | boolean |
| `--sort` | Sort by pid, name or age | pid | String |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI