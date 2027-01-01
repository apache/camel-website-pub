# camel cmd reload

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Trigger reloading Camel

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel cmd reload [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration. (default selects all) |

## Examples

```bash
camel cmd reload
camel cmd reload myapp --wait
camel cmd reload myapp --wait --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--json` | The outcome of --wait as JSON |  | boolean |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `--wait` | Reload the files changed since the last scan of dev mode now, and wait for the outcome: the files reloaded, or why the reload failed |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI