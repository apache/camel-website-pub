# camel cmd chaos-suggest

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Suggest chaos rules to try in a running integration, per route (camel-chaos, for development only)

Guide: [Camel CLI - Chaos Commands](../camel-jbang-chaos.md)

## Usage

```bash
camel cmd chaos-suggest [options] [<name>]
```

The rules come from what the routes do: an HTTP call without a circuit breaker (the service answers with an error, or does not answer in time), a circuit breaker (the service is down for a while), a call that the input may repeat (Kafka, JMS: the call is made twice), a dead letter channel (it fails too), a hand-off to another route over seda (the next route fails, and no message may be lost between the two), an input from outside (the route fails at its entry, the polls fail, the route stalls), and then two faults at once (an outage while the dead letter channel fails, a slow service that also fails). The most worth trying come first, each with why, the command that adds it, and how to feed the route with messages (curl, a file, or camel cmd send), unless it feeds itself. Nothing is added.

Without a name or pid, the only integration that runs, or the only one with chaos switched on.

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of the running Camel integration (must match one); without it, the only one running, or the only one with chaos switched on |

## Examples

```bash
camel cmd chaos-suggest
camel cmd chaos-suggest myApp
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI