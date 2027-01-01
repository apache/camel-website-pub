# camel catalog recipe

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Search and display curated Camel integration-pattern recipes

Guide: [Camel CLI - Getting Started](../camel-jbang-getting-started.md)

## Usage

```bash
camel catalog recipe [options] [<query>...]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<query>` | Text to search in recipe names, components, EIPs and descriptions |

## Examples

```bash
camel catalog recipe
camel catalog recipe kafka
camel catalog recipe --id=idempotent-consumer
camel catalog recipe --id=idempotent-consumer --output=recipe.md
camel catalog recipe --id=idempotent-consumer --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--camel-version` | To use a different Camel version than the default version |  | String |
| `--download` | Whether to allow automatic downloading JAR dependencies (over the internet) | true | boolean |
| `--fresh` | Make sure we use fresh (i.e. non-cached) resources | false | boolean |
| `--id` | Display one recipe by its exact recipe ID |  | String |
| `--json` | Output in JSON Format |  | boolean |
| `--limit` | Maximum search results (1-20); an unfiltered index lists all recipes | 20 | int |
| `--output,-o` | Write Markdown output to a .md file |  | String |
| `--repo,--repos` | Additional maven repositories for download on-demand (Use commas to separate multiple repositories) |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel catalog](camel-jbang-catalog.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI