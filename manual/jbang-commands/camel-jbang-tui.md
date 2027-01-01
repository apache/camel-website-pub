# camel tui

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Terminal UI to monitor and manage running Camel integrations

Guide: [Camel TUI Getting Started](../camel-jbang-tui-getting-started.md)

> **Note**
> This command is provided by the `tui` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add tui` adds it ahead of time.

## Usage

```bash
camel tui [options] [<name>]
camel tui <subcommand>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of a running Camel integration, or the directory of a project to open (it need not be running) |

## Subcommands

 
| Subcommand | Description |
| --- | --- |
| [monitor](camel-jbang-tui-monitor.md) | Live dashboard for monitoring Camel integrations |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--defaults` | Start with the default settings, as a new user sees the TUI; changes last for the session and are not saved |  | boolean |
| `--mcp` | Enable embedded MCP server for AI agent access to the TUI |  | boolean |
| `--mcp-port` | MCP server port | 8123 | int |
| `--panel-theme` | Color theme of the shell (F6) and AI (F8) panels, by name as for --theme, or 'same' for the main theme (overrides the Panel Theme setting for this session) |  | String |
| `--record` | Play a .tape file in the TUI and record it to an Asciinema .cast file |  | String |
| `--record-duration` | Maximum duration in milliseconds captured by --record | 120000 | int |
| `--record-fps` | Frames per second captured by --record | 10 | int |
| `--record-size` | Size of the recorded terminal for --record, as <cols>x<rows> | 200x50 | String |
| `--refresh` | Refresh interval in milliseconds | 100 | long |
| `--theme` | Color theme by name, such as dark, light or dracula (Tab completes the names; F2 > Screen > Themes lists them all); overrides the persisted preference for this session |  | String |
| `--web` | Enable browser-accessible terminal (WebSocket) server; without an interactive terminal it serves browsers only |  | boolean |
| `--web-port` | Web terminal server port | 8090 | int |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI