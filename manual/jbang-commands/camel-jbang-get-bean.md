# camel get bean

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List beans in a running Camel integration

Guide: [Camel CLI - Managing Integrations](../camel-jbang-managing.md)

## Usage

```bash
camel get bean [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel get bean
camel get bean --filter=myBean
camel get bean --scope=user
camel get bean --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--dsl` | Include only beans from YAML or XML DSL | false | boolean |
| `--filter` | Filter beans names (use all to include all beans) | all | String |
| `--internal` | Include internal Camel beans | false | boolean |
| `--json` | Output in JSON Format |  | boolean |
| `--nulls` | Include null values | true | boolean |
| `--properties` | Show bean properties | true | boolean |
| `--scope` | Filter beans by scope: all, user (excludes Camel/Spring/Quarkus/JDK), camel, spring, quarkus | all | String |
| `--sort` | Sort by name or type | name | String |
| `--timeout` | How long to wait for the integration to answer, in millis or as a duration such as 30s | 10000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel get](camel-jbang-get.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI