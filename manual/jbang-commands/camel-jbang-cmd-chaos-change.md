# camel cmd chaos-change

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Change a chaos rule of a running integration (camel-chaos, for development only)

Guide: [Camel CLI - Chaos Commands](../camel-jbang-chaos.md)

## Usage

```bash
camel cmd chaos-change [options] [<name>]
```

The new rule replaces the rule with that id, and starts with new counts and a new end time; it is the next version of the id. The report keeps the replaced version.

Without a name or pid, it changes the rule of the only integration that runs, or of the only one with chaos switched on; when that is not clear, it fails with the list of the running integrations (exit code 2).

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of the running Camel integration (must match one); without it, the only one running, or the only one with chaos switched on |

## Examples

```bash
camel cmd chaos-change --id=r1 --rule='endpoint=kafka:orders* delay duration=5s rate=0.5 until=5m'
camel cmd chaos-change myApp --id=r2 --rule='endpoint=http:stock* error status=503 rate=0.5'
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--id` _(required)_ | The id of the rule, such as r1 |  | String |
| `--rule` _(required)_ | The new rule, one rule in its one-line text form, as one entry of camel.chaos.rules |  | String |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI