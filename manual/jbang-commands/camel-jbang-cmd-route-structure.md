# camel cmd route-structure

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Dump Camel route structure

Guide: [Camel CLI - Diagnostics](../camel-jbang-diagnostics.md)

## Usage

```bash
camel cmd route-structure [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Source file name, or name/pid of a running Camel integration |

## Examples

```bash
camel cmd route-structure
camel cmd route-structure --filter=myRoute
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--brief` | To show less detailed route structure |  | boolean |
| `--compile` | Whether to compile Java source files and load their routes. By default Java routes are read by the Java DSL parser, without compiling them | false | boolean |
| `--description` | To show description instead of code |  | boolean |
| `--filter` | Filter route by filename or route id (multiple names can be separated by comma) |  | String |
| `--ignore-loading-error` | Whether to ignore route loading and compilation errors (use this with care!) | false | boolean |
| `--json` | Output in JSON Format |  | boolean |
| `--raw` | To output raw without metadata |  | boolean |
| `--sort` | Sort route by name or id | name | String |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `--varied` | To show only the steps that have been reached with more than one body type or format, as the running integration has seen them (the message history records them, such as with camel run --dev) |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI