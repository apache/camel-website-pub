# camel cmd chaos-remove

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Remove a chaos rule of a running integration (camel-chaos, for development only)

Guide: [Camel CLI - Chaos Commands](../camel-jbang-chaos.md)

## Usage

```bash
camel cmd chaos-remove [options] [<name>]
```

The rule stays in the report as removed. Use chaos-clear to remove all rules. Without a name or pid, it removes the rule of the only integration that runs, or of the only one with chaos switched on; when that is not clear, it fails with the list of the running integrations (exit code 2).

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of the running Camel integration (must match one); without it, the only one running, or the only one with chaos switched on |

## Examples

```bash
camel cmd chaos-remove --id=r1
camel cmd chaos-remove myApp --id=r1
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--id` _(required)_ | The id of the rule, such as r1 |  | String |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI