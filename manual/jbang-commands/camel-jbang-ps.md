# camel ps

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List running Camel integrations

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel ps [options]
```

## Examples

```bash
camel ps
camel ps --sort=name
camel ps --watch
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--json` | Output in JSON Format |  | boolean |
| `--pid` | List only pid in the output |  | boolean |
| `--remote` | Break down counters into remote/total pairs |  | boolean |
| `--sort` | Sort by pid, name or age | pid | String |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI