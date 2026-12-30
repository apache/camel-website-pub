# camel get error

Get captured routing errors of Camel integrations

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel get error [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--ago` | Filter by time window, e.g. 60s, 5m, 1h |  | String |
| `--detail` | Show full details of each error entry |  | boolean |
| `--diagram` | Display a route diagram with the error path highlighted |  | boolean |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--exception` | Filter by exception type (substring match) |  | String |
| `--handled` | Filter by handled status (true or false) |  | String |
| `--id` | Filter by exchange ID |  | String |
| `--json` | Output in JSON Format |  | boolean |
| `--last` | Show only the last (newest) error with full details |  | boolean |
| `--limit` | Maximum number of entries to display |  | int |
| `--logging-color` | Use colored logging | true | boolean |
| `--route` | Filter by route ID |  | String |
| `--show` | Comma-separated detail sections to show: body, headers, properties, variables, history, stackTrace, or 'all' for all sections |  | String |
| `--sort` | Sort by pid, name or age | pid | String |
| `--theme` | Diagram color theme (ascii, unicode, dark, light, colorful, transparent, or custom) | unicode | String |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI