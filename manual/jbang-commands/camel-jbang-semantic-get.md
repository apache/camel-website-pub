# camel semantic get

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List semantic definitions and expert contracts

Guide: [Camel CLI - Semantic Commands](../camel-jbang-semantic.md)

## Usage

```bash
camel semantic get [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of a running Camel integration |

## Examples

```bash
camel semantic get my-app --json
camel semantic get my-app --expert=guard
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--expert` | Show the operations and parameter contract of this expert |  | String |
| `--json` | Output a single JSON document |  | boolean |
| `--timeout` | Timeout waiting for the integration, in millis or as a duration such as 30s | 60000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel semantic](camel-jbang-semantic.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI