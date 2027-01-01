# camel dependency

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Displays all Camel dependencies required to run

Guide: [Camel CLI - Dependencies and Vulnerabilities](../camel-jbang-dependencies.md)

## Usage

```bash
camel dependency <subcommand>
```

## Subcommands

 
| Subcommand | Description |
| --- | --- |
| [audit](camel-jbang-dependency-audit.md) | Checks the dependencies for known vulnerabilities (CVEs) with OSV.dev and the Apache Camel security advisories |
| [copy](camel-jbang-dependency-copy.md) | Copies all Camel dependencies required to run to a specific directory |
| [list](camel-jbang-dependency-list.md) | Displays all Camel dependencies required to run |
| [outdated](camel-jbang-dependency-outdated.md) | Lists the dependencies with newer versions, or a version other than the one Camel brings |
| [runtime](camel-jbang-dependency-runtime.md) | Display Camel runtime and version for given Maven project |
| [update](camel-jbang-dependency-update.md) | Updates dependencies in Maven pom.xml or Java source files (JBang style) |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI