# camel cmd

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Performs commands in the running Camel integrations, such as start/stop route, or change logging levels.

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel cmd <subcommand>
```

## Subcommands

 
| Subcommand | Description |
| --- | --- |
| [browse](camel-jbang-cmd-browse.md) | Browse pending messages on endpoints |
| [chaos-add](camel-jbang-cmd-chaos-add.md) | Add chaos rules to a running integration (camel-chaos, for development only) |
| [chaos-change](camel-jbang-cmd-chaos-change.md) | Change a chaos rule of a running integration (camel-chaos, for development only) |
| [chaos-clear](camel-jbang-cmd-chaos-clear.md) | Remove all chaos rules of running integrations (camel-chaos, for development only) |
| [chaos-experiment](camel-jbang-cmd-chaos-experiment.md) | Run one chaos experiment in the exploration of a running integration: add its rules, send its traffic, wait for the verdict, and end it |
| [chaos-explore](camel-jbang-cmd-chaos-explore.md) | Let there be chaos: an AI explores by itself how a running integration copes with faults, for a time budget, and reports what held and what broke |
| [chaos-explore-finish](camel-jbang-cmd-chaos-explore-finish.md) | Finish the chaos exploration of a running integration before its deadline |
| [chaos-explore-start](camel-jbang-cmd-chaos-explore-start.md) | Start a chaos exploration in a running integration: a time to try chaos rules in, that camel-chaos enforces |
| [chaos-load](camel-jbang-cmd-chaos-load.md) | Load a chaos scenario into a running integration (camel-chaos, for development only) |
| [chaos-remove](camel-jbang-cmd-chaos-remove.md) | Remove a chaos rule of a running integration (camel-chaos, for development only) |
| [chaos-suggest](camel-jbang-cmd-chaos-suggest.md) | Suggest chaos rules to try in a running integration, per route (camel-chaos, for development only) |
| [disable-processor](camel-jbang-cmd-disable-processor.md) | Disable Camel processor |
| [enable-processor](camel-jbang-cmd-enable-processor.md) | Enable Camel processor |
| [gc](camel-jbang-cmd-gc.md) | Trigger Java Memory Garbage Collector |
| [heap-dump](camel-jbang-cmd-heap-dump.md) | Write a heap dump (.hprof) file for deep memory analysis |
| [heap-histogram](camel-jbang-cmd-heap-histogram.md) | Display class-level heap memory usage in a running Camel integration |
| [load](camel-jbang-cmd-load.md) | Loads new source files into an existing Camel |
| [logger](camel-jbang-cmd-logger.md) | List or change logging levels |
| [memory-leak](camel-jbang-cmd-memory-leak.md) | Diagnose memory leaks in a running Camel integration |
| [receive](camel-jbang-cmd-receive.md) | Receive and dump messages from remote endpoints |
| [reload](camel-jbang-cmd-reload.md) | Trigger reloading Camel |
| [replay](camel-jbang-cmd-replay.md) | Send recorded messages to a route again and compare the answers, and what the route sends, with the recorded ones |
| [reset-stats](camel-jbang-cmd-reset-stats.md) | Reset performance statistics |
| [resume-route](camel-jbang-cmd-resume-route.md) | Resume Camel routes |
| [route-diagram](camel-jbang-cmd-route-diagram.md) | Display Camel route diagram in the terminal |
| [route-dump](camel-jbang-cmd-route-dump.md) | Dump Camel route in XML, YAML, or Java DSL format |
| [route-structure](camel-jbang-cmd-route-structure.md) | Dump Camel route structure |
| [route-topology](camel-jbang-cmd-route-topology.md) | Display inter-route topology connections |
| [send](camel-jbang-cmd-send.md) | Send messages to endpoints |
| [span](camel-jbang-cmd-span.md) | Display OpenTelemetry spans from running Camel integrations |
| [sql](camel-jbang-cmd-sql.md) | Execute SQL query on a DataSource |
| [start-group](camel-jbang-cmd-start-group.md) | Start Camel route groups |
| [start-route](camel-jbang-cmd-start-route.md) | Start Camel routes |
| [stop-group](camel-jbang-cmd-stop-group.md) | Stop Camel route groups |
| [stop-route](camel-jbang-cmd-stop-route.md) | Stop Camel routes |
| [stub](camel-jbang-cmd-stub.md) | Browse stub endpoints |
| [suspend-route](camel-jbang-cmd-suspend-route.md) | Suspend Camel routes |
| [thread-dump](camel-jbang-cmd-thread-dump.md) | List threads in a running Camel integration |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI