# camel plugin delete

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Removes a plugin

Guide: [Camel CLI - Plugins](../camel-jbang-plugins.md)

## Usage

```bash
camel plugin delete [options] <plugin>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<plugin>` _(required)_ | The Camel plugin to remove |

## Examples

```bash
camel plugin delete my-cmd
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--plugin-config` | Path to a custom plugin configuration file or directory. Only applies to the plugin subcommands; for plugin commands themselves (e.g. 'camel kubernetes'), set CAMEL\_CLI\_PLUGIN\_CONFIG instead. |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel plugin](camel-jbang-plugin.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI