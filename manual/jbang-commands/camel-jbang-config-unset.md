# camel config unset

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Remove user configuration value

Guide: [Camel CLI - Configuration](../camel-jbang-configuration.md)

## Usage

```bash
camel config unset [options] <key>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<key>` _(required)_ | Configuration key |

## Examples

```bash
camel config unset myKey
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--global` | Use global or local configurations |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel config](camel-jbang-config.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI