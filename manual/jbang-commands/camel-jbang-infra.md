# camel infra

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List and Run external services for testing and prototyping

Guide: [Camel CLI - Dev Services](../camel-jbang-dev-services.md)

## Usage

```bash
camel infra [options]
camel infra <subcommand>
```

## Subcommands

 
| Subcommand | Description |
| --- | --- |
| [get](camel-jbang-infra-get.md) | Displays running service(s) information |
| [list](camel-jbang-infra-list.md) | Displays available external services |
| [log](camel-jbang-infra-log.md) | Displays external service logs |
| [ps](camel-jbang-infra-ps.md) | Displays running services |
| [restart](camel-jbang-infra-restart.md) | Restarts a running external service |
| [run](camel-jbang-infra-run.md) | Run an external service |
| [stop](camel-jbang-infra-stop.md) | Shuts down running external services |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--json` | Output in JSON Format |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI