# camel wrapper

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Install Camel wrapper scripts for version pinning

Guide: [Camel CLI - Export to Maven](../camel-jbang-projects.md)

## Usage

```bash
camel wrapper [options]
```

## Examples

```bash
camel wrapper
camel wrapper --camel-version=4.18.2
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--camel-version` | Camel version to pin (defaults to current version) |  | String |
| `--command-name` | The name of the command to use (camel or camelw) | camel | String |
| `--dir,--directory` | Directory where wrapper files will be created | . | String |
| `--repo-url` | Maven repository URL for downloading the launcher | https://repo1.maven.org/maven2 | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI