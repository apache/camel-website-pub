# camel get

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get status of Camel integrations

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel get [options]
camel get <subcommand>
```

## Subcommands

 
| Subcommand | Description |
| --- | --- |
| [about](camel-jbang-get-about.md) | Get what an integration does and what has happened: its purpose, what comes in, its routes, what goes out, and the last minutes |
| [bean](camel-jbang-get-bean.md) | List beans in a running Camel integration |
| [blocked](camel-jbang-get-blocked.md) | Get blocked messages of Camel integrations |
| [chaos](camel-jbang-get-chaos.md) | Get the chaos rules of running integrations, or their report (camel-chaos) |
| [circuit-breaker](camel-jbang-get-circuit-breaker.md) | Get status of Circuit Breaker EIPs |
| [consumer](camel-jbang-get-consumer.md) | Get status of Camel consumers |
| [context](camel-jbang-get-context.md) | Get status of Camel integrations |
| [count](camel-jbang-get-count.md) | Get total and failed exchanges |
| [datasource](camel-jbang-get-datasource.md) | Get status of DataSource connection pools |
| [endpoint](camel-jbang-get-endpoint.md) | Get usage of Camel endpoints |
| [error](camel-jbang-get-error.md) | Get captured routing errors of Camel integrations |
| [event](camel-jbang-get-event.md) | Get latest events of Camel integrations |
| [genai](camel-jbang-get-genai.md) | Display the model calls, agent runs and tool calls of the Camel AI components |
| [groovy](camel-jbang-get-groovy.md) | Groovy Sources used of Camel integrations |
| [group](camel-jbang-get-group.md) | Get status of Camel route groups |
| [health](camel-jbang-get-health.md) | Get health check status of running Camel integrations |
| [history](camel-jbang-get-history.md) | History of latest completed exchange |
| [inflight](camel-jbang-get-inflight.md) | Get inflight messages of Camel integrations |
| [internal-task](camel-jbang-get-internal-task.md) | List internal tasks of Camel integrations |
| [kafka](camel-jbang-get-kafka.md) | List Kafka consumers of Camel integrations |
| [metric](camel-jbang-get-metric.md) | Get metrics (micrometer) of running Camel integrations |
| [platform-http](camel-jbang-get-platform-http.md) | Get embedded HTTP services of Camel integrations |
| [processor](camel-jbang-get-processor.md) | Get status of Camel processors |
| [producer](camel-jbang-get-producer.md) | Get status of Camel producers |
| [properties](camel-jbang-get-properties.md) | List configuration properties |
| [rest](camel-jbang-get-rest.md) | Get REST services of Camel integrations |
| [route](camel-jbang-get-route.md) | Get status of Camel routes |
| [route-controller](camel-jbang-get-route-controller.md) | List status of route controller |
| [sanitizer](camel-jbang-get-sanitizer.md) | Get the violations the exchange sanitizer reported in running integrations (camel-sanitizer) |
| [service](camel-jbang-get-service.md) | Get services of Camel integrations |
| [source](camel-jbang-get-source.md) | Display Camel route source code |
| [sql-trace](camel-jbang-get-sql-trace.md) | Get SQL query trace data |
| [startup-recorder](camel-jbang-get-startup-recorder.md) | Display startup recording |
| [timeline](camel-jbang-get-timeline.md) | Get what the routes did per second, the errors, and the failed and slowest exchanges |
| [transformer](camel-jbang-get-transformer.md) | Get list of data type transformers |
| [variable](camel-jbang-get-variable.md) | List variables of Camel integrations |
| [vault](camel-jbang-get-vault.md) | List secrets from security vaults |

## Examples

```bash
camel get
camel get route
camel get health
camel get endpoint
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI