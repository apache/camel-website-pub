# camel config set

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Set user configuration value

Guide: [Camel CLI - Configuration](../camel-jbang-configuration.md)

## Usage

```bash
camel config set [options] <key=value>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<key=value>` _(required)_ | Configuration parameter (ex. key=value) |

## Examples

```bash
camel config set camel-version=4.10.0
camel config set runtime=spring-boot
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--global` | Use global or local configuration |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel config](camel-jbang-config.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI