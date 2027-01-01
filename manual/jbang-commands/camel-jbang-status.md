# camel status

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The state of a running Camel integration in one call: where it runs and its files, its routes, health, last errors and last reload, its JVM, and the end of its log

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel status [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of the running Camel integration (default: the only one running) |

## Examples

```bash
camel status
camel status myapp --json
camel status myapp --log-lines=50
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--errors` | How many of the last errors to show | 5 | int |
| `--json` | Output in JSON Format: one document, with the routes as camel get route has them, and the log records newest first |  | boolean |
| `--log-lines` | How many of the last log records to show | 20 | int |
| `--mask` | Whether to mask the endpoint URIs of the routes to avoid printing sensitive information such as password or access keys | true | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI