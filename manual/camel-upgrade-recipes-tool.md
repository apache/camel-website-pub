# Apache Camel Upgrade Recipes

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The [Camel Upgrade Recipes](https://github.com/apache/camel-upgrade-recipes) are [OpenRewrite](https://docs.openrewrite.org) recipes that make some of the changes of a Camel upgrade in your project for you, starting with the new Camel version. Use them together with the [upgrade guides](camel-4x-upgrade-guide.md) when you upgrade a Camel Main or Camel Spring Boot project.

> **Note**
> The recipes do not migrate a project fully. They make the changes that can be done automatically, and you make the other changes that the upgrade guides describe by hand. The [release notes](https://github.com/apache/camel-upgrade-recipes/blob/main/release_notes.adoc) of the recipes list what each release covers.

## The recipes

The recipes are released as two Maven artifacts with the group ID `org.apache.camel.upgrade`:

 
| Artifact | For |
| --- | --- |
| `camel-upgrade-recipes` | Camel Main projects. The `org.apache.camel.upgrade.CamelMigrationRecipe` recipe upgrades to the Camel version of the recipes release. |
| `camel-spring-boot-upgrade-recipes` | Camel Spring Boot projects. The `org.apache.camel.upgrade.CamelSpringBootMigrationRecipe` recipe upgrades to the Camel version of the recipes release. |

Recent releases of the recipes also have a recipe per LTS line, which upgrades to the newest patch release of that line, such as `Camel422LTSMigrationRecipe` and `CamelSpringBoot422LTSMigrationRecipe` for the 4.22.x line.

> **Warning**
> The recipes are not meant for Camel Quarkus projects. Upgrade those with the Quarkus update tooling (`quarkus update`, or the `update` goal of the `quarkus-maven-plugin`), which runs the Camel Quarkus recipes too.

> **Tip**
> OpenRewrite parses your code, so the project must compile before you run the recipes. Commit your work first, so you can review the changes the recipes make.

## Running the recipes with the Camel CLI

The `camel update` commands of the [Camel CLI](camel-jbang.md) find the recipes and run them with the right OpenRewrite Maven plugin version. Run them from the project directory that has the `pom.xml`:

```bash
camel update check <version>
camel update list
camel update run <version> --dry-run
camel update run <version>
```

`camel update check` lists what the version changes for the components your project uses, and changes nothing. `camel update list` shows the versions you can upgrade to, and `--dry-run` shows the changes without making them. Without a version, `camel update run` upgrades a Camel Main or Spring Boot project to the Camel version of the Camel CLI. Use `--runtime=spring-boot` for a Spring Boot project, and `--runtime=quarkus` for a Camel Quarkus project (which runs the Quarkus update tooling).

See [Checking an update](camel-jbang-upgrade.md#_checking_an_update), and [Automated updates (OpenRewrite)](camel-jbang-upgrade.md#_automated_updates_openrewrite) for the versions you can use (including the patch releases of an LTS line) and all the options.

## Running the recipes with Maven

You can also run the recipes with the OpenRewrite Maven plugin directly. To upgrade a Camel Main project to the newest Camel release:

```bash
mvn -U org.openrewrite.maven:rewrite-maven-plugin:run \
  -Drewrite.recipeArtifactCoordinates=org.apache.camel.upgrade:camel-upgrade-recipes:LATEST \
  -Drewrite.activeRecipes=org.apache.camel.upgrade.CamelMigrationRecipe
```

To upgrade a Camel Spring Boot project to the newest Camel release:

```bash
mvn -U org.openrewrite.maven:rewrite-maven-plugin:run \
  -Drewrite.recipeArtifactCoordinates=org.apache.camel.upgrade:camel-spring-boot-upgrade-recipes:LATEST \
  -Drewrite.activeRecipes=org.apache.camel.upgrade.CamelSpringBootMigrationRecipe
```

To stop at an earlier release, replace `LATEST` with a release of the recipes. To upgrade to the newest patch release of an LTS line, use the LTS recipe of that line as the active recipe. Use `dryRun` instead of `run` to see the changes without making them.