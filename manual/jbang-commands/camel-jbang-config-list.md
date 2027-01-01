# camel config list

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Displays user configuration

Guide: [Camel CLI - Configuration](../camel-jbang-configuration.md)

## Usage

```bash
camel config list [options]
```

## Examples

```bash
camel config list
camel config list --global
camel config list --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--global` | Use global or local configuration |  | boolean |
| `--json` | Output in JSON Format: one entry per key, with its scope (local or global) |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel config](camel-jbang-config.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI