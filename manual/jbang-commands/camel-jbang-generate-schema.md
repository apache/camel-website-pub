# camel generate schema

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Create a JSON schema for a given Camel component and Java Object

Guide: [Camel CLI - Generate Routes and Code](../camel-jbang-generate.md)

> **Note**
> This command is provided by the `generate` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add generate` adds it ahead of time.

## Usage

```bash
camel generate schema [options] <component> <class>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<component>` _(required)_ | Camel component name (e.g., 'fhir', 'http', 'jms') |
| `<class>` _(required)_ | Fully qualified class name (e.g., 'org.hl7.fhir.r4.model.Patient') |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--camel-version` | Camel version to use |  | String |
| `--download` | Whether to allow automatic downloading JAR dependencies (over the internet) | true | boolean |
| `--fresh` | Make sure we use fresh (i.e. non-cached) resources | false | boolean |
| `--output` | Output file path (default: stdout) |  | String |
| `--repo,--repos` | Additional maven repositories for download on-demand (Use commas to separate multiple repositories) |  | String |
| `--verbose` | Enable verbose logging |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel generate](camel-jbang-generate.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI