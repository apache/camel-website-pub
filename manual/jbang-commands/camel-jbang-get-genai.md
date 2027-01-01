# camel get genai

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Display the model calls, agent runs and tool calls of the Camel AI components

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel get genai [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get genai
camel get genai --content
camel get genai --id 7
camel get genai --watch
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--content` | Show the question of each agent run (recorded at camel.aiObservability.level=full) |  | boolean |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--id` | Show one call (an agent run, a model call or a tool call) with its messages |  | String |
| `--json` | Output the answer of the genai dev console as JSON |  | boolean |
| `--limit` | The number of the newest agent runs and model calls to show | 20 | int |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI