# camel plugin update

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Update the community plugins to the releases built for this Camel CLI

Guide: [Camel CLI - Plugins](../camel-jbang-plugins.md)

## Usage

```bash
camel plugin update [options] [<name>]
```

Only a community plugin whose release camel plugin add selected is changed. A plugin added with --version or --gav, a plugin of the Apache Camel project, and a plugin added before the CLI selected releases are only reported.

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | The plugin to update (default: all the plugins) |

## Examples

```bash
camel plugin update
camel plugin update forage
camel plugin update --dry-run
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--dry-run` | Report what would change, without downloading the plugins or changing anything |  | boolean |
| `--plugin-config` | Path to a custom plugin configuration file or directory. Only applies to the plugin subcommands; for plugin commands themselves (e.g. 'camel kubernetes'), set CAMEL\_CLI\_PLUGIN\_CONFIG instead. |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel plugin](camel-jbang-plugin.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI