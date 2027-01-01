# camel generate rest

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Generate REST DSL source code from OpenApi specification

Guide: [Camel CLI - Generate Routes and Code](../camel-jbang-generate.md)

> **Note**
> This command is provided by the `generate` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add generate` adds it ahead of time.

## Usage

```bash
camel generate rest [options]
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--dto` | Generate Java Data Objects |  | boolean |
| `--input` _(required)_ | OpenApi specification file name |  | String |
| `--openapi-version` _(deprecated)_ | Deprecated: not used, as the OpenAPI version (3.0 or 3.1) is read from the specification | 3.0 | String |
| `--output` | Output REST DSL file name |  | String |
| `--package` | Package for generated Java models | model | String |
| `--routes` | Generate routes (only in YAML) |  | boolean |
| `--runtime` | Runtime (camel-main, spring-boot, quarkus) | quarkus | RuntimeType |
| `--type` | REST DSL type (YAML or XML) | yaml | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel generate](camel-jbang-generate.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI