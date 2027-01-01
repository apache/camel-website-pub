# camel dependency runtime

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Display Camel runtime and version for given Maven project

Guide: [Camel CLI - Dependencies and Vulnerabilities](../camel-jbang-dependencies.md)

## Usage

```bash
camel dependency runtime [options] <pom.xml>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<pom.xml>` _(required)_ | The pom.xml to analyze |

## Examples

```bash
camel dependency runtime
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--download` | Whether to allow automatic downloading JAR dependencies (over the internet) | true | boolean |
| `--fresh` | Make sure we use fresh (i.e. non-cached) resources | false | boolean |
| `--json` | Output in JSON Format |  | boolean |
| `--repo,--repos` | Additional maven repositories for download on-demand (Use commas to separate multiple repositories) |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel dependency](camel-jbang-dependency.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI