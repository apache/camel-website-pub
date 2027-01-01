# camel edit

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Edit Camel with suggestions and diagnostics

Guide: [Camel CLI - Development Tools](../camel-jbang-devtools.md)

> **Note**
> This command is provided by the `edit` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add edit` adds it ahead of time.

## Usage

```bash
camel edit [options] <file>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<file>` _(required)_ | Name of file |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI