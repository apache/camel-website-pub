# camel test ps

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List running Citrus tests

Guide: [Camel CLI - Testing Plugin](../camel-jbang-test.md)

> **Note**
> This command is provided by the `test` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add test` adds it ahead of time.

## Usage

```bash
camel test ps [options]
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--pid` | List only pid in the output |  | boolean |
| `--sort` | Sort by pid, name or age | pid | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel test](camel-jbang-test.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI