# camel cmd disable-processor

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Disable Camel processor

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel cmd disable-processor [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel cmd disable-processor --id=myId
camel cmd disable-processor myApp --id=myId
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--id` | Processor ids (multiple ids can be separated by comma) | \* | String |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI