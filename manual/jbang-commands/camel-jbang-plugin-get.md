# camel plugin get

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get installed plugins

Guide: [Camel CLI - Plugins](../camel-jbang-plugins.md)

## Usage

```bash
camel plugin get [options]
```

## Examples

```bash
camel plugin get
camel plugin get --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--json` | Output in JSON Format |  | boolean |
| `--plugin-config` | Path to a custom plugin configuration file or directory. Only applies to the plugin subcommands; for plugin commands themselves (e.g. 'camel kubernetes'), set CAMEL\_CLI\_PLUGIN\_CONFIG instead. |  | String |
| `--repos` | Display maven repository column | false | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel plugin](camel-jbang-plugin.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI