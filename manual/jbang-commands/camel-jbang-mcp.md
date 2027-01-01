# camel mcp

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

MCP server for AI coding assistants

Guide: [Camel CLI MCP Server](../camel-jbang-mcp.md)

> **Note**
> This command is provided by the `mcp` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add mcp` adds it ahead of time.

## Usage

```bash
camel mcp [options]
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--http` | Enable HTTP transport (Streamable HTTP and SSE). Default uses STDIO transport. | false | boolean |
| `--log-level` | Log level (ERROR, WARN, INFO, DEBUG, TRACE) | WARN | String |
| `--port` | HTTP server port (only used with --http) | 8080 | int |
| `--version` | Camel MCP server version to use (default: current Camel version). It is downloaded from Maven the first time. |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI