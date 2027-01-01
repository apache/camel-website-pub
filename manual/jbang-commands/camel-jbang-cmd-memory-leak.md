# camel cmd memory-leak

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Diagnose memory leaks in a running Camel integration

Guide: [Camel CLI - Diagnostics](../camel-jbang-diagnostics.md)

## Usage

```bash
camel cmd memory-leak [options] [<name>]
```

Note: Sizes are sampled during the recording window, not total heap usage. A longer recording captures more samples and shows larger totals for the same leak. Use values to compare classes relative to each other, not as absolute heap numbers.

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel cmd memory-leak --start
camel cmd memory-leak --start --duration 60
camel cmd memory-leak --stop
camel cmd memory-leak --status
camel cmd memory-leak --query
camel cmd memory-leak --query --min-size 1MB
camel cmd memory-leak --query --stacktrace
camel cmd memory-leak --start --mode dual
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--duration` | Recording duration in seconds (auto-stops after this time) | 60 | int |
| `--min-size` | Only show samples with total size above this value (e.g. 1024, 10KB, 1MB). Default 1KB in dual mode to filter noise | 0 | String |
| `--mode` | Recording mode: dual (default, two recordings with trend comparison) or single (one recording) | dual | String |
| `--query` | Query cached results from the last recording |  | boolean |
| `--stacktrace` | Show allocation stack trace for each sample |  | boolean |
| `--start` | Start a JFR recording for OldObjectSample events |  | boolean |
| `--status` | Check recording status |  | boolean |
| `--stop` | Stop the active recording and display results |  | boolean |
| `--top` | Show only the top N samples | 50 | int |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI