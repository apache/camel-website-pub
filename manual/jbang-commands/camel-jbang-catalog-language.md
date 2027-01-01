# camel catalog language

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List expression languages from the Camel Catalog

Guide: [Camel CLI - Getting Started](../camel-jbang-getting-started.md)

## Usage

```bash
camel catalog language [options]
```

## Examples

```bash
camel catalog language
camel catalog language --filter=simple
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--camel-version` | To use a different Camel version than the default version |  | String |
| `--display-gav` | Display Maven GAV instead of name | false | boolean |
| `--download` | Whether to allow automatic downloading JAR dependencies (over the internet) | true | boolean |
| `--filter` | Filter by name or description |  | String |
| `--fresh` | Make sure we use fresh (i.e. non-cached) resources | false | boolean |
| `--json` | Output in JSON Format |  | boolean |
| `--quarkus-artifact-id` _(deprecated)_ | Deprecated. This value is not used anymore. It is kept only for backwards compatibility and will be removed in Camel 5.x. Camel commands may use either 'quarkus-bom' or 'quarkus-camel-bom' artifactIds depending on the context. | quarkus-bom | String |
| `--quarkus-ext-registry` | The base URI of Quarkus Extension Registry. The default is https://registry.quarkus.io unless camel.jbang.quarkus.platform.url system property is set (the "/client/platforms" suffix is removed if present). |  | String |
| `--quarkus-group-id` | groupId of Quarkus Platform BOM; honored only if --quarkus-version is set | io.quarkus.platform | String |
| `--quarkus-version` | version of Quarkus Platform BOM; the default value is looked up in Quarkus Extension Registry |  | String |
| `--repo,--repos` | Additional maven repositories for download on-demand (Use commas to separate multiple repositories) |  | String |
| `--runtime` | Runtime (camel-main, spring-boot, quarkus) |  | RuntimeType |
| `--since-after` | Filter by version more recent (inclusive) |  | String |
| `--since-before` | Filter by version older (inclusive) |  | String |
| `--sort` | Sort by name, support-level, or description | name | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel catalog](camel-jbang-catalog.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI