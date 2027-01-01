# camel validate

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Validate Camel source code

Guide: [Camel CLI - Validation](../camel-jbang-validation.md)

> **Note**
> This command is provided by the `validate` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add validate` adds it ahead of time.

## Usage

```bash
camel validate <subcommand>
```

## Subcommands

 
| Subcommand | Description |
| --- | --- |
| [normalize](camel-jbang-validate-normalize.md) | Normalize YAML routes to canonical (explicit) form |
| [properties](camel-jbang-validate-properties.md) | Validate Camel configuration in properties files |
| [source](camel-jbang-validate-source.md) | Validate any Camel source file: YAML, properties, Java, XSLT, XML |
| [yaml](camel-jbang-validate-yaml.md) | Parse and validate YAML routes |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI