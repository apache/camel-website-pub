# camel hawtio

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Launch Hawtio web console

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel hawtio [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel hawtio
camel hawtio --port=8090
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--host` | Hostname to bind the Hawtio web console to | 127.0.0.1 | String |
| `--open-url,--openUrl` | To automatic open Hawtio web console in the web browser (without an interactive terminal the default is false) | true | boolean |
| `--port` | Port number to use for Hawtio web console (port 8888 by default) | 8888 | int |
| `--version` | Version of the Hawtio web console | 5.3.0 | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI