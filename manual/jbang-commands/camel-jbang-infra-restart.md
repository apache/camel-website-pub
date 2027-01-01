# camel infra restart

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Restarts a running external service

Guide: [Camel CLI - Dev Services](../camel-jbang-dev-services.md)

## Usage

```bash
camel infra restart [options] <service>...
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<service>` _(required)_ | Service name (and optional implementation) |

## Examples

```bash
camel infra restart kafka
camel infra restart kafka --background
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--background` | Run in the background | false | boolean |
| `--background-wait` | How long to wait for the service in the background to start, before returning, in millis or as a duration such as 2m (true waits 60 seconds, false does not wait) | 60s | long |
| `--json` | Output in JSON Format |  | boolean |
| `--kill` | To force killing the process (SIGKILL) when stopping |  | boolean |
| `--log` | Log container output to console |  | boolean |
| `--port` | Override the default port for the service |  | Integer |
| `--prop,--property` | Service properties, ex. --property=ollama.model=qwen2.5:0.5b |  | List |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel infra](camel-jbang-infra.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI