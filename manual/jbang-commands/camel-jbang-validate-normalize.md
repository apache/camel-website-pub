# camel validate normalize

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Normalize YAML routes to canonical (explicit) form

Guide: [Camel CLI - Validation](../camel-jbang-validation.md)

> **Note**
> This command is provided by the `validate` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add validate` adds it ahead of time.

## Usage

```bash
camel validate normalize [options] <files>...
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<files>` _(required)_ | The Camel YAML source files to normalize. |

## Examples

The command parses YAML routes and rewrites them in canonical form, expanding all shorthands and implicit expressions. The normalized output is valid against both the classic and canonical schemas. See [YAML DSL](../../components/4.22.x/others/yaml-dsl.md) for the differences between the classic and canonical schemas.

Normalize a YAML route and print to console:

```bash
camel validate normalize myroute.yaml
```

Normalize and write to a file:

```bash
camel validate normalize --output normalized.yaml myroute.yaml
```

Normalize multiple files into a directory:

```bash
camel validate normalize --output normalized/ routes/*.yaml
```

### Before and after

Given the following YAML route using classic shorthands:

```yaml
- route:
    from:
      uri: timer:yaml
      steps:
        - setBody:
            expression:
              simple:
                expression: "Hello Camel from ${routeId}"
        - log:
            message: "${body}"
```

Running `camel validate normalize myroute.yaml` produces the canonical form:

```yaml
- route:
    from:
      uri: timer:yaml
      steps:
        - setBody:
            expression:
              simple:
                expression: "Hello Camel from ${routeId}"
        - log:
            message: "${body}"
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--download` | Whether to allow automatic downloading JAR dependencies (over the internet) | true | boolean |
| `--fresh` | Make sure we use fresh (i.e. non-cached) resources | false | boolean |
| `--output` | File or directory to write normalized output. If not specified, output is printed to console. A directory (an existing one, or a name ending with /) gets one file per input file, with the name of the input file; input files with the same name are written as <parent directory>-<name> (or <name>-<n>, with the first number no other file uses, when that clashes too), and what was not loaded from an input file goes to normalized.yaml. A file gets the routes of all the input files merged. The output must not overwrite one of the input files. |  | String |
| `--repo,--repos` | Additional maven repositories for download on-demand (Use commas to separate multiple repositories) |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel validate](camel-jbang-validate.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI