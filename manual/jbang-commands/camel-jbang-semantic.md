# camel semantic

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List semantic definitions and expert contracts

Guide: [Camel CLI - Semantic Commands](../camel-jbang-semantic.md)

## Usage

```bash
camel semantic [options] [<name>]
camel semantic <subcommand>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of a running Camel integration |

## Subcommands

 
| Subcommand | Description |
| --- | --- |
| [audit](camel-jbang-semantic-audit.md) | Retrieve retained expert evaluations and related lifecycle records |
| [eval](camel-jbang-semantic-eval.md) | Evaluate a semantic definition or expert operation |
| [get](camel-jbang-semantic-get.md) | List semantic definitions and expert contracts |
| [monitoring](camel-jbang-semantic-monitoring.md) | Read current semantic measurements |

## Examples

```bash
camel semantic my-app
camel semantic get my-app --expert=guard
camel semantic eval my-app --evaluation=safe --body='Sample message' --json
camel semantic audit my-app --category=evaluation --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--expert` | Show the operations and parameter contract of this expert |  | String |
| `--json` | Output a single JSON document |  | boolean |
| `--timeout` | Timeout waiting for the integration, in millis or as a duration such as 30s | 60000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI