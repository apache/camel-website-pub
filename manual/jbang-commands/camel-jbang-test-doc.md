# camel test doc

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Show the Citrus YAML test DSL: the actions and their keys, the endpoints, functions and validation matchers

Guide: [Camel CLI - Testing Plugin](../camel-jbang-test.md)

> **Note**
> This command is provided by the `test` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add test` adds it ahead of time.

## Usage

```bash
camel test doc [options] [<page>...]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<page>` | What to show: an action (http, http:sendRequest, camel:cli:run), endpoints, endpoints:<type>, configuration, functions, matchers, or a function or matcher by name (default: the DSL with its actions) |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--all` | Show the advanced keys of an action or endpoint too |  | boolean |
| `--json` | Output in JSON format, as the MCP tool camel\_catalog\_doc answers name=citrus-test |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel test](camel-jbang-test.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI