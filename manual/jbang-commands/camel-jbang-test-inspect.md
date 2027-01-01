# camel test inspect

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Inspect a Citrus test and its source code in order to provide detailed information such as used endpoints as well as required modules and dependencies.

Guide: [Camel CLI - Testing Plugin](../camel-jbang-test.md)

> **Note**
> This command is provided by the `test` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add test` adds it ahead of time.

## Usage

```bash
camel test inspect [options] <file>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<file>` _(required)_ | Path to the test file (or a github link) |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel test](camel-jbang-test.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI