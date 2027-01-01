# camel top

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Top status of Camel integrations

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel top [options]
camel top <subcommand>
```

## Subcommands

 
| Subcommand | Description |
| --- | --- |
| [context](camel-jbang-top-context.md) | Top status of Camel integrations |
| [group](camel-jbang-top-group.md) | Top performing route groups |
| [processor](camel-jbang-top-processor.md) | Top performing processors |
| [route](camel-jbang-top-route.md) | Top performing routes |
| [source](camel-jbang-top-source.md) | List top processors (source) in a running Camel integration |

## Examples

```bash
camel top
camel top route
camel top processor
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI