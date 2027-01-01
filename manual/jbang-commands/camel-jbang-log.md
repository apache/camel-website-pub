# camel log

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Tail logs from running Camel integrations

Guide: [Camel CLI - Logs, History and Tracing](../camel-jbang-tracing.md)

## Usage

```bash
camel log [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration, or of the run that ended with --previous. (default selects all) |

## Examples

```bash
camel log hello
camel log *
camel log hello --tail=50
camel log hello --previous
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--find` | Find and highlight matching text (ignore case). |  | String\[\] |
| `--follow` | Keep following and outputting new log lines (press enter to exit). Without an interactive terminal the default is false, unless --duration is given. | true | boolean |
| `--grep` | Filter logs to only output lines matching text (ignore case). |  | String\[\] |
| `--logging-color` | Use colored logging | true | boolean |
| `--prefix` | Print prefix with running Camel integration name. auto=only prefix when running multiple integrations. true=always prefix. false=prefix off. | auto | String |
| `--previous` | Print the log of the previous run of the integration instead: the last run of that name that ended, such as one that failed to start (like kubectl logs --previous). | false | boolean |
| `--since` | Return logs newer than a relative duration like 5s, 2m, or 1h. The value is in seconds if no unit specified. |  | String |
| `--startup` | Only shows logs from the starting phase to make it quick to look at how Camel was started. | false | boolean |
| `--tail` | The number of lines from the end of the logs to show. Use -1 to read from the beginning. Use 0 to read only new lines. Defaults to showing all logs from beginning. | \-1 | int |
| `--timestamp` | Print timestamp. | true | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI