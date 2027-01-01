# camel get properties

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List configuration properties

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel get properties [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get properties
camel get properties --verbose
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--internal` | Whether to include internal configuration |  | boolean |
| `--json` | Output in JSON Format |  | boolean |
| `--mask` | Whether to mask configuration values to avoid printing sensitive information such as password or access keys | true | boolean |
| `--sort` | Sort by pid, name or key | pid | String |
| `--startup` | List only startup configuration |  | boolean |
| `--verbose` | Whether to include more details |  | boolean |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI