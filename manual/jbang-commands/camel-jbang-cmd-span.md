# camel cmd span

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Display OpenTelemetry spans from running Camel integrations

Guide: [Camel CLI - Logs, History and Tracing](../camel-jbang-tracing.md)

## Usage

```bash
camel cmd span [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel cmd span
camel cmd span --sort=duration
camel cmd span --trace=4bb73039
camel cmd span --flat
camel cmd span --filter=kafka
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--filter` | Filter by trace ID, route, component, or exchange ID (substring match) |  | String |
| `--flat` | Show flat list of individual spans instead of grouped traces |  | boolean |
| `--json` | Output the spans in JSON Format |  | boolean |
| `--limit` | Maximum number of spans to display | 500 | int |
| `--logging-color` | Use colored logging | true | boolean |
| `--sort` | Sort by trace, route, from, spans, routes, status, or duration |  | String |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `--trace` | Show waterfall view for a specific trace ID (substring match) |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI