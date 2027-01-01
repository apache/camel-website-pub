# camel validate properties

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Validate Camel configuration in properties files

Guide: [Camel CLI - Validation](../camel-jbang-validation.md)

> **Note**
> This command is provided by the `validate` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add validate` adds it ahead of time.

## Usage

```bash
camel validate properties [options] <files>...
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<files>` _(required)_ | The properties files to validate. |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--json` | Output in JSON Format: valid, file and errors of each file, as the MCP tool camel\_validate\_source answers |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel validate](camel-jbang-validate.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI