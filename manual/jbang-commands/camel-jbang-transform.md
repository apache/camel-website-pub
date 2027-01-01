# camel transform

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Transform message or Camel routes

Guide: [Camel CLI - Data Transformation](../camel-jbang-transforming.md)

## Usage

```bash
camel transform <subcommand>
```

## Subcommands

 
| Subcommand | Description |
| --- | --- |
| [dataweave](camel-jbang-transform-dataweave.md) | Convert DataWeave scripts to DataSonnet format |
| [message](camel-jbang-transform-message.md) | Transform message from one format to another, in an empty Camel that it starts in the background |
| [route](camel-jbang-transform-route.md) | Transform Camel routes to XML, YAML or Java format |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI