# camel plugin add

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Add a plugin, such as kubernetes or tui, which adds its own commands to this CLI

Guide: [Camel CLI - Plugins](../camel-jbang-plugins.md)

## Usage

```bash
camel plugin add [options] <name>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` _(required)_ | The Camel plugin to add |

## Examples

```bash
camel plugin add --command=my-cmd --gav=com.foo:bar:1.0
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--artifactId` | Maven artifactId |  | String |
| `--command` | The command that the plugin uses |  | String |
| `--description` | A short description of the plugin |  | String |
| `--first-version` | First version of this plugin |  | String |
| `--gav` | Maven group and artifact coordinates. |  | String |
| `--groupId` | Maven groupId | org.apache.camel | String |
| `--plugin-config` | Path to a custom plugin configuration file or directory. Only applies to the plugin subcommands; for plugin commands themselves (e.g. 'camel kubernetes'), set CAMEL\_CLI\_PLUGIN\_CONFIG instead. |  | String |
| `--repo,--repos` | Additional maven repositories to use for downloading the plugin (Use commas to separate multiple repositories) |  | String |
| `--version` | Maven artifact version |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel plugin](camel-jbang-plugin.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI