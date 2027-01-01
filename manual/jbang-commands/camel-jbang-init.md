# camel init

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Creates a new Camel integration

Guide: [Camel CLI - Getting Started](../camel-jbang-getting-started.md)

## Usage

```bash
camel init [options] [<file>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<file>` | Name of integration file (or a github link) |

## Examples

```bash
camel init hello.java
camel init hello.yaml
camel init hello.xml
camel init --list
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--clean-dir,--clean-directory` | Whether to clean directory first (deletes all files in directory) |  | boolean |
| `--dir,--directory` | Directory relative path where the new Camel integration will be saved | . | String |
| `--force` | Overwrite a file that exists already (by default the command fails instead) |  | boolean |
| `--from-kamelet` | To be used when extending an existing Kamelet |  | String |
| `--kamelets-version` | Apache Camel Kamelets version (auto-detected from classpath if not set) |  | String |
| `--list` | List available templates |  | boolean |
| `--repo,--repos` | Additional maven repositories (Use commas to separate multiple repositories) |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI