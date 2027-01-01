# camel cmd chaos-load

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Load a chaos scenario into a running integration (camel-chaos, for development only)

Guide: [Camel CLI - Chaos Commands](../camel-jbang-chaos.md)

## Usage

```bash
camel cmd chaos-load [options] <file> [<name>]
```

A scenario is a file of the project, such as test/chaos/outage.chaos, with one rule per line, # comments and an optional seed= line, which makes it fail the same messages each time. The phases of an experiment come from from= and until= of its rules. Loading it removes the rules there are and starts a new report, then adds the rules of the scenario, all or none: a line that is not valid is refused with its line number, and the rules there are stay.

To start with a scenario: camel run --chaos=test/chaos/outage.chaos

Without a name or pid, the scenario goes to the only integration that runs, or the only one with chaos switched on; when that is not clear, the command fails with the list of the running integrations (exit code 2).

## Arguments

 
| Argument | Description |
| --- | --- |
| `<file>` _(required)_ | The scenario file, such as test/chaos/outage.chaos |
| `<name>` | Name or pid of the running Camel integration (must match one); without it, the only one running, or the only one with chaos switched on |

## Examples

```bash
camel cmd chaos-load test/chaos/outage.chaos
camel cmd chaos-load test/chaos/outage.chaos myApp
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI