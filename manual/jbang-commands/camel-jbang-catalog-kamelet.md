# camel catalog kamelet

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List Kamelets from the Kamelet Catalog

Guide: [Camel CLI - Getting Started](../camel-jbang-getting-started.md)

## Usage

```bash
camel catalog kamelet [options]
```

## Examples

```bash
camel catalog kamelet
camel catalog kamelet --type=source
camel catalog kamelet --filter=kafka
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--download` | Whether to allow automatic downloading JAR dependencies (over the internet) | true | boolean |
| `--filter` | Filter by name or description |  | String |
| `--fresh` | Make sure we use fresh (i.e. non-cached) resources | false | boolean |
| `--json` | Output in JSON Format |  | boolean |
| `--kamelets-version` | Apache Camel Kamelets version (auto-detected from classpath if not set) |  | String |
| `--repo,--repos` | Additional maven repositories for download on-demand (Use commas to separate multiple repositories) |  | String |
| `--sort` | Sort by name, type, support-level, or description | name | String |
| `--type,--filter-type` | Filter by type: source, sink, or action |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel catalog](camel-jbang-catalog.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI