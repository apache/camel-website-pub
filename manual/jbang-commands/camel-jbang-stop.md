# camel stop

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Shuts down running Camel integrations

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel stop [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration(s). Without a name, the one integration that runs (use --all when several run) |

## Examples

```bash
camel stop hello
camel stop --all
camel stop 12345
camel stop hello --timeout=2m
camel stop hello --kill
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--all` | Stop all running Camel integrations |  | boolean |
| `--kill` | To force killing the process (SIGKILL) |  | boolean |
| `--no-wait` | Do not wait for the integration to stop |  | boolean |
| `--timeout` | How long to wait for the integration to stop, in millis or as a duration such as 30s | 60000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI