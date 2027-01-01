# camel cmd chaos-explore-finish

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Finish the chaos exploration of a running integration before its deadline

Guide: [Camel CLI - Chaos Commands](../camel-jbang-chaos.md)

## Usage

```bash
camel cmd chaos-explore-finish [options] [<name>]
```

The rules are removed (an open experiment is ended with what came of it so far), and the journal stays in the report (camel get chaos --report) until the next exploration starts or the report is reset.

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of the running Camel integration (must match one); without it, the only one running, or the only one with chaos switched on |

## Examples

```bash
camel cmd chaos-explore-finish
camel cmd chaos-explore-finish myApp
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