# camel update check

Check what an update of a Camel project to a newer version brings, without changing the project

Guide: [Camel CLI - Export to Maven](../camel-jbang-projects.md)

## Usage

```bash
camel update check [options] [<version>]
```

Exits 1 when --fail-on finds something, so a CI job fails.

## Arguments

 
| Argument | Description |
| --- | --- |
| `<version>` | The Camel version to update to, such as 4.22.3, or 4.22 for its newest known release. The default is the Camel version of the Camel CLI. |

## Examples

```bash
camel update check
camel update check 4.22.3
camel update check 4.24.0 --from=4.18.2 --all
camel update check --fail-on=security
camel update check --json --details
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--all` | Lists all the notes about Camel itself (such as camel-core), not only the breaking changes |  | boolean |
| `--details` | Prints the whole text of the notes, with their links |  | boolean |
| `--download` | Whether to allow automatic downloading JAR dependencies (over the internet) | true | boolean |
| `--fail-on` | Exits 1 when the Camel version in use has a security advisory for what the project uses (security), is past its end of life (eol), or either of them (any) | none | String |
| `--fresh` | Make sure we use fresh (i.e. non-cached) resources | false | boolean |
| `--from` | The Camel version in use. By default it is read from the pom.xml, or from camel.jbang.camel-version in application.properties. |  | String |
| `--json` | Output in JSON Format |  | boolean |
| `--repo,--repos` | Additional maven repositories for download on-demand (Use commas to separate multiple repositories) |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel update](camel-jbang-update.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI