# camel plugin

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Manage plugins that add sub-commands to this CLI

Guide: [Camel CLI - Plugins](../camel-jbang-plugins.md)

## Usage

```bash
camel plugin <subcommand>
```

## Subcommands

 
| Subcommand | Description |
| --- | --- |
| [add](camel-jbang-plugin-add.md) | Add a plugin, such as kubernetes or tui, which adds its own commands to this CLI |
| [delete](camel-jbang-plugin-delete.md) | Removes a plugin |
| [get](camel-jbang-plugin-get.md) | Get installed plugins |
| [list](camel-jbang-plugin-list.md) | List all available plugins |
| [update](camel-jbang-plugin-update.md) | Update the community plugins to the releases built for this Camel CLI |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI