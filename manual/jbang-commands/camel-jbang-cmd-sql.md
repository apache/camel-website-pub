# camel cmd sql

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Execute SQL query on a DataSource

Guide: [Camel CLI - Diagnostics](../camel-jbang-diagnostics.md)

## Usage

```bash
camel cmd sql [options] <name>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` _(required)_ | Name or pid of running Camel integration |

## Examples

```bash
camel cmd sql myApp --query="SELECT * FROM orders"
camel cmd sql myApp --query="SELECT * FROM users" --datasource=myDS --max-rows=50
camel cmd sql myApp --query="file:query.sql"
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--datasource` | Name of the DataSource bean (auto-detected if only one exists) |  | String |
| `--json` | Output in JSON Format |  | boolean |
| `--max-rows` | Maximum number of rows to return | 100 | int |
| `--query,--sql` _(required)_ | The SQL query to execute, or file:<path> to load from a file |  | String |
| `--query-timeout` | Query timeout in seconds | 30 | int |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI