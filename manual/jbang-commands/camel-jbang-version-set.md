# camel version set

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Set/change current Camel version

Guide: [Camel CLI - Versions and Upgrades](../camel-jbang-upgrade.md)

## Usage

```bash
camel version set [options] [<version>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<version>` | Camel version |

## Examples

```bash
camel version set 4.10.0
camel version set --runtime=spring-boot 4.10.0
camel version set --reset
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--global` | Use global or local configuration |  | boolean |
| `--repo,--repos` | Maven repository for downloading the dependencies (Use commas to separate multiple repositories) |  | String |
| `--reset` | Reset by removing the version settings: camel-version, kamelets-version, repos and runtime |  | boolean |
| `--runtime` | Runtime (camel-main, spring-boot, quarkus) |  | RuntimeType |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel version](camel-jbang-version.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI