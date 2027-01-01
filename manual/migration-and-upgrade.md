# Apache Camel Migration and Upgrade Guides

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel has a new minor release every one to two months. The project keeps backward compatibility where it can, but a release can still bring a change that you must act on when you upgrade, such as a removed option or a new default. The guides on this page list these changes, release by release.

## Which guide to read

 
| You upgrade | Read |
| --- | --- |
| Within Camel 4.x, such as from 4.18 to 4.22 | [Camel 4.x Upgrade Guide](camel-4x-upgrade-guide.md): the guide of every release after yours, up to and including the release you upgrade to. |
| From Camel 3.x to 4.x | [Camel 3.x to 4.0 Migration Guide](camel-4-migration-guide.md) (from Camel 3.20 or newer), then the [Camel 4.x Upgrade Guide](camel-4x-upgrade-guide.md). |
| Within Camel 3.x | [Camel 3.x Upgrade Guide](camel-3x-upgrade-guide.md). |
| From Camel 2.x to 3.x | [Camel 2.x to 3.0 Migration Guide](camel-3-migration-guide.md). |

## How to upgrade

1.  Read every guide between the release you use and the release you upgrade to. Some releases are LTS releases (such as 4.18.x and 4.22.x) with patch releases of their own; the [Camel 4.x Upgrade Guide](camel-4x-upgrade-guide.md#_upgrading_across_several_releases) shows how to upgrade from one LTS line to the next. The command `camel update check` of the Camel CLI lists the entries of the 4.x guides that are about the components your project uses, see [Checking an update](camel-jbang-upgrade.md#_checking_an_update).
    
2.  Run the [Camel Upgrade Recipes](camel-upgrade-recipes-tool.md) (OpenRewrite) to make part of the changes automatically, for example with `camel update run` of the Camel CLI.
    
3.  Make the remaining changes by hand, then build and test your application.
    

> **Tip**
> The guides are written to be read by people and AI coding assistants alike. You can let an assistant run `camel update check` with `--json`, or point it at the guides between two releases, and ask it to apply the entries that concern your project. See [Upgrading with an AI coding assistant](camel-4x-upgrade-guide.md#_upgrading_with_an_ai_coding_assistant).