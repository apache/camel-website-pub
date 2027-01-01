# camel update list

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List available update versions for Camel and its runtime variants

Guide: [Camel CLI - Versions and Upgrades](../camel-jbang-upgrade.md)

## Usage

```bash
camel update list [options]
```

## Examples

```bash
camel update list
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--json` | Output in JSON Format |  | boolean |
| `--repo,--repos` | Additional maven repositories for download on-demand (Use commas to separate multiple repositories) |  | String |
| `--use-cache` | Use Maven cache |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel update](camel-jbang-update.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI