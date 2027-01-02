# Apache Camel 4.x Upgrade Guide

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

This page lists the upgrade guides of the Camel 4.x releases, and explains how to upgrade across several releases. Each guide says what changed in one release, and what you must change in your application to upgrade to it.

> **Important**
> If you are migrating from Camel 3.x, use the [Camel 3.x to 4.0 Migration Guide](camel-4-migration-guide.md) first.

## Upgrade guides per release

The guide of a release covers the upgrade from the previous release. The guide of an LTS release also has a section for each of its patch releases at the top, such as "Upgrading from 4.22.2 to 4.22.3".

  
| Guide | Upgrade | LTS |
| --- | --- | --- |
| [Camel 4.25](camel-4x-upgrade-guide-4_25.md) | 4.24 to 4.25 |  |
| [Camel 4.24](camel-4x-upgrade-guide-4_24.md) | 4.23 to 4.24 |  |
| [Camel 4.23](camel-4x-upgrade-guide-4_23.md) | 4.22 to 4.23 |  |
| [Camel 4.22](camel-4x-upgrade-guide-4_22.md) | 4.21 to 4.22, and the 4.22.x patch releases | LTS |
| [Camel 4.21](camel-4x-upgrade-guide-4_21.md) | 4.20 to 4.21 |  |
| [Camel 4.20](camel-4x-upgrade-guide-4_20.md) | 4.19 to 4.20 |  |
| [Camel 4.19](camel-4x-upgrade-guide-4_19.md) | 4.18 to 4.19 |  |
| [Camel 4.18](camel-4x-upgrade-guide-4_18.md) | 4.17 to 4.18, and the 4.18.x patch releases | LTS |
| [Camel 4.17](camel-4x-upgrade-guide-4_17.md) | 4.16 to 4.17 |  |
| [Camel 4.16](camel-4x-upgrade-guide-4_16.md) | 4.15 to 4.16 |  |
| [Camel 4.15](camel-4x-upgrade-guide-4_15.md) | 4.14 to 4.15 |  |
| [Camel 4.14](camel-4x-upgrade-guide-4_14.md) | 4.13 to 4.14, and the 4.14.x patch releases | LTS |
| [Camel 4.13](camel-4x-upgrade-guide-4_13.md) | 4.12 to 4.13 |  |
| [Camel 4.12](camel-4x-upgrade-guide-4_12.md) | 4.11 to 4.12 |  |
| [Camel 4.11](camel-4x-upgrade-guide-4_11.md) | 4.10 to 4.11 |  |
| [Camel 4.10](camel-4x-upgrade-guide-4_10.md) | 4.9 to 4.10, and the 4.10.x patch releases | LTS |
| [Camel 4.9](camel-4x-upgrade-guide-4_9.md) | 4.8 to 4.9 |  |
| [Camel 4.8](camel-4x-upgrade-guide-4_8.md) | 4.7 to 4.8, and the 4.8.x patch releases | LTS |
| [Camel 4.7](camel-4x-upgrade-guide-4_7.md) | 4.6 to 4.7 |  |
| [Camel 4.6](camel-4x-upgrade-guide-4_6.md) | 4.5 to 4.6 |  |
| [Camel 4.5](camel-4x-upgrade-guide-4_5.md) | 4.4 to 4.5 |  |
| [Camel 4.4](camel-4x-upgrade-guide-4_4.md) | 4.3 to 4.4, and the 4.4.x patch releases | LTS |
| [Camel 4.3](camel-4x-upgrade-guide-4_3.md) | 4.2 to 4.3 |  |
| [Camel 4.2](camel-4x-upgrade-guide-4_2.md) | 4.1 to 4.2 |  |
| [Camel 4.1](camel-4x-upgrade-guide-4_1.md) | 4.0 to 4.1 |  |
| [Camel 4.0](camel-4-migration-guide.md) | 3.x to 4.0, and the first 4.0.x patch releases | LTS |

## How a guide is organized

### Order of the entries

Within a section, the entries are in this order, so you can look up the modules your application uses:

1.  Overviews (removed, deprecated, breaking changes), changes that are about no single module (libraries such as Jackson or Spring Boot, the Kamelets), and modules that are deprecated or removed as a whole.
    
2.  The core modules: `camel-api`, `camel-core`, `camel-main`, `camel-support`, `camel-management` and the DSLs.
    
3.  The other modules, A-Z by the name the entry starts with, such as `camel-kafka - ...`.
    
4.  The Camel CLI and the tooling: `camel-jbang`, `camel-jbang-mcp`, the Maven plugins, `camel-test` and `camel-test-infra`.
    

### Impact of an entry

An entry starts with its impact: what happens to an application that upgrades and changes nothing.

 
| Impact | Meaning |
| --- | --- |
| Breaking | The application fails to compile, to start or at runtime, or gives a wrong result, unless you change code or configuration. For example a removed or renamed option, header, class or component, or a value that is now refused. |
| Behavior change | The application still works, but behaves differently: a changed default, output, header value, error or log message. Check whether your application relies on it; usually you change nothing. |
| Deprecation | Something is deprecated, and works as before. Plan to move off it before it is removed. |
| Good to know | No action, and no difference for an application that works as documented: a library upgrade without API changes for you, or a fix of something that failed before. |

An entry with several changes has the highest impact of them. When an entry has sub-sections, the impact under its heading covers them all. Every 4.x upgrade guide has the impact on every entry.

## LTS and non-LTS releases

Camel has a new minor release every one to two months. Some of them are Long Term Support (LTS) releases:

 
| Kind | Releases |
| --- | --- |
| LTS | Patch releases with fixes (such as 4.22.1, 4.22.2, …​) for about one year after the first release of the line. |
| Non-LTS | The `.0` release (such as 4.23.0). Fixes come with the next minor release. |

The 4.x LTS lines, with the release data of the Camel catalog:

  
| LTS line | First release | Supported until |
| --- | --- | --- |
| 4.22.x | August 2026 | August 2027 |
| 4.18.x | February 2026 | February 2027 |
| 4.14.x | August 2025 | August 2026 |
| 4.10.x | February 2025 | February 2026 |
| 4.8.x | September 2024 | September 2025 |
| 4.4.x | February 2024 | February 2025 |
| 4.0.x | August 2023 | August 2024 |
> **Tip**
> `camel version list --lts` shows the LTS releases and how long they are supported, from the newest release data. See [Listing available releases](camel-jbang-upgrade.md#_listing_available_releases).

## Upgrading across several releases

You can upgrade from a 4.x release to any later one in one step, but do not skip a guide: read every guide after the release you use, up to and including the release you upgrade to.

For example, to upgrade from 4.18.x (LTS) to 4.22.x (LTS):

1.  Read the guides of [4.19](camel-4x-upgrade-guide-4_19.md), [4.20](camel-4x-upgrade-guide-4_20.md) and [4.21](camel-4x-upgrade-guide-4_21.md).
    
2.  Read the section "Upgrading Camel 4.21 to 4.22" of the [4.22](camel-4x-upgrade-guide-4_22.md) guide.
    
3.  Read the patch release sections of the 4.22 guide, up to the 4.22.x release you upgrade to.
    
4.  Run the [Camel Upgrade Recipes](camel-upgrade-recipes-tool.md), which make part of the changes for you.
    
5.  Make the remaining changes that the guides describe, then build and test your application.
    

To stay on an LTS line, read only the patch release sections of its guide, from the release you use up to the release you upgrade to.

### Listing the entries that concern your project

The guides between two releases have hundreds of entries, and most of them are about components your application does not use. The `camel update check` command of the [Camel CLI](camel-jbang.md) (since Camel 4.25) reads your project and lists the entries that concern it, the breaking changes first. It changes nothing. Run it from the project directory that has the `pom.xml`:

```bash
camel update check 4.25.0
camel update check 4.25.0 --details
```

With `--details` you get the whole text of the entries. The command also lists the security advisories that the upgrade fixes, the components in use that are removed or deprecated, and the Java version the newer release needs. A component that only another library brings in is not seen, so the guides stay the reference. See [Checking an update](camel-jbang-upgrade.md#_checking_an_update).

## Upgrading with an AI coding assistant

The guides are written to be read by people and AI coding assistants alike. Most entries are under a heading that names the component or topic (such as `camel-kafka`), and say what changed and what to change in your application.

To let an AI coding assistant help with an upgrade, give it the entries that concern your project, and ask it to apply them. Review and test the result as you would any other change. The assistant can get the entries in several ways:

-   **Camel CLI**: `camel update check <version> --json --details` prints them as one JSON document (since Camel 4.25).
    
-   **Camel MCP server**: the `camel_migration_check` tool of the [Camel MCP server](camel-jbang-mcp.md) gives the same report for a project directory (since Camel 4.25). Its `camel_migration_guide_search` tool searches the guides for a component or a term, and its `camel_migration_recipes` tool returns the commands that run the upgrade recipes.
    
-   **The guides as JSON**: the `camel-catalog` JAR has every 4.x guide as data (since Camel 4.25), which the CLI, the MCP server and the Camel TUI use too. See [The upgrade guides as JSON](#_the_upgrade_guides_as_json).
    
-   **llms.txt**: point the assistant at `https://camel.apache.org/llms/upgrade.md`, which tells it all of this, and the steps of an upgrade.
    
-   **The guides themselves**: point the assistant at the guides between the release you use and the release you upgrade to, such as the 4.19 to 4.22 guides for an upgrade from 4.18.x to 4.22.x. Every guide is also a Markdown page: replace `.html` with `.md` in its URL.
    

The first three are the recommended ways for an AI assistant: it gets only the entries that concern the project, and can apply each of them to your code. The [Camel Upgrade Recipes](#_camel_upgrade_recipes) only make the changes that can be automated. You can use both, such as the recipes first and the assistant for the rest.

### The upgrade guides as JSON

The `org.apache.camel:camel-catalog` JAR has the 4.x guides up to its own release in `org/apache/camel/catalog/upgrade-guides/`: an `index.json`, and a file per guide with its entries. Use the JAR of the release you upgrade to, or of a newer one. An entry has:

 
| Field | Description |
| --- | --- |
| `id` | The identifier of the entry. |
| `from, to` | The upgrade the entry is about, such as `4.23` and `4.24`, or `4.22.2` and `4.22.3` for a patch release. |
| `change` | The identifier of the change. Entries with the same value are the same change, such as one that is also in a patch release of an LTS line. |
| `title` | The heading of the entry. |
| `components` | The artifacts the entry is about, such as `camel-kafka`. Not set for an entry about no single module. |
| `kind` | `change`, `deprecation` or `removal`. |
| `impact` | `breaking`, `behavior`, `deprecation` or `info`, see [Impact of an entry](#_impact_of_an_entry). |
| `summary, text` | The first sentence, and the whole entry as Markdown. |
| `url` | The entry on the Camel website. |

## Camel Upgrade Recipes

The [Camel Upgrade Recipes](https://github.com/apache/camel-upgrade-recipes) (OpenRewrite) make some of the changes of an upgrade for you. You still need to read the guides and make the other changes by hand. See [Camel Upgrade Recipes](camel-upgrade-recipes-tool.md) for how to run them.