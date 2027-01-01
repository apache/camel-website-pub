# camel test

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Manage tests for Camel applications

Guide: [Camel CLI - Testing Plugin](../camel-jbang-test.md)

> **Note**
> This command is provided by the `test` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add test` adds it ahead of time.

## Usage

```bash
camel test <subcommand>
```

## Subcommands

 
| Subcommand | Description |
| --- | --- |
| [agent](camel-jbang-test-agent.md) | Manage Citrus agents |
| [doc](camel-jbang-test-doc.md) | Show the Citrus YAML test DSL: the actions and their keys, the endpoints, functions and validation matchers |
| [init](camel-jbang-test-init.md) | Creates a new Citrus test |
| [inspect](camel-jbang-test-inspect.md) | Inspect a Citrus test and its source code in order to provide detailed information such as used endpoints as well as required modules and dependencies. |
| [ps](camel-jbang-test-ps.md) | List running Citrus tests |
| [run](camel-jbang-test-run.md) | Run as local Citrus test |
| [validate](camel-jbang-test-validate.md) | Check Citrus tests against the test schema and catalog of Citrus, before they run |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI