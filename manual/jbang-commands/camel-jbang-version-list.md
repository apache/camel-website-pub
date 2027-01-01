# camel version list

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Displays available Camel versions

Guide: [Camel CLI - Versions and Upgrades](../camel-jbang-upgrade.md)

## Usage

```bash
camel version list [options]
```

## Examples

```bash
camel version list
camel version list --runtime=spring-boot
camel version list --lts
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--date-format` | The format to show the date (such as dd-MM-yyyy) | MMMM yyyy | String |
| `--days` | Whether to include days since release | true | boolean |
| `--download` | Whether to allow automatic downloading JAR dependencies (over the internet) | true | boolean |
| `--eol` | Include releases that are end-of-life | true | boolean |
| `--fresh` | Make sure we use fresh (i.e. non-cached) resources | false | boolean |
| `--from-date` | Filter by release date (inclusive) |  | String |
| `--from-version` | Filter by Camel version (inclusive). Will start from 4.0 if no version ranges provided. |  | String |
| `--json` | Output in JSON Format | false | boolean |
| `--lts` | Only show LTS supported releases | false | boolean |
| `--patch` | Whether to include patch releases (x.y.z) | true | boolean |
| `--quarkus-ext-registry` | The base URI of Quarkus Extension Registry. The default is https://registry.quarkus.io unless camel.jbang.quarkus.platform.url system property is set (the "/client/platforms" suffix is removed if present). |  | String |
| `--rc` | Include also milestone or RC releases | false | boolean |
| `--repo,--repos` | Additional maven repositories for download on-demand (Use commas to separate multiple repositories) |  | String |
| `--runtime` | Runtime (camel-main, spring-boot, quarkus) | camel-main | RuntimeType |
| `--sort` | Sort by (version, date, or days) | version | String |
| `--tail` | The number of lines from the end of the table to show. |  | int |
| `--to-date` | Filter by release date (exclusive) |  | String |
| `--to-version` | Filter by Camel version (exclusive) |  | String |
| `--vendor` | Vendor of Apache Camel distribution to use when filtering versions |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel version](camel-jbang-version.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI