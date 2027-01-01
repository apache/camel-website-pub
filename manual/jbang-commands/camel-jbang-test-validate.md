# camel test validate

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Check Citrus tests against the test schema and catalog of Citrus, before they run

Guide: [Camel CLI - Testing Plugin](../camel-jbang-test.md)

> **Note**
> This command is provided by the `test` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add test` adds it ahead of time.

## Usage

```bash
camel test validate [options] [<files>...]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<files>` | The tests to check (default: the tests in the test directory) |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--json` | Output in JSON format: valid, file, errors, notes, fixes and message of each test, as the MCP tool camel\_validate\_source answers |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel test](camel-jbang-test.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI