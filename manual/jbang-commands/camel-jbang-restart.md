# camel restart

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Restarts running Camel integrations (stop + re-launch)

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel restart [options] <name>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` _(required)_ | Name or pid of running Camel integration |

## Examples

```bash
camel restart hello
camel restart 12345
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--timeout` | How long to wait for the integration to stop, and again to start, in millis or as a duration such as 30s | 60000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI