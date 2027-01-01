# camel get source

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Display Camel route source code

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel get source [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get source
camel get source --filter=myRoute
camel get source --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--filter` | Filter source by filename (multiple names can be separated by comma) |  | String |
| `--json` | Output in JSON Format |  | boolean |
| `--sort` | Sort source by name | name | String |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI