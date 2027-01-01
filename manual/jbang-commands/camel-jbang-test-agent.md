# camel test agent

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Manage Citrus agents

Guide: [Camel CLI - Testing Plugin](../camel-jbang-test.md)

> **Note**
> This command is provided by the `test` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add test` adds it ahead of time.

## Usage

```bash
camel test agent <subcommand>
```

## Subcommands

 
| Subcommand | Description |
| --- | --- |
| [run](camel-jbang-test-agent-run.md) | Runs tests on the agent server |
| [start](camel-jbang-test-agent-start.md) | Starts the Citrus agent as a server |
| [stop](camel-jbang-test-agent-stop.md) | Stop the Citrus agent service |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel test](camel-jbang-test.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI