# camel cmd route-dump

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Dump Camel route in XML, YAML, or Java DSL format

Guide: [Camel CLI - Diagnostics](../camel-jbang-diagnostics.md)

## Usage

```bash
camel cmd route-dump [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel cmd route-dump
camel cmd route-dump --format=yaml
camel cmd route-dump --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--filter` | Filter route by filename or route id (multiple names can be separated by comma) |  | String |
| `--format` | Output format (xml, yaml, or java) | yaml | String |
| `--json` | Output in JSON Format |  | boolean |
| `--raw` | To output raw without metadata |  | boolean |
| `--sort` | Sort route by name or id | name | String |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `--uri-as-parameters` | Whether to expand URIs into separated key/value parameters (only in use for YAML format) | true | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI