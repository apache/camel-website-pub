# camel doctor

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Checks the environment and reports potential issues

Guide: [Installing the Camel CLI Launcher](../camel-jbang-launcher-install.md)

## Usage

```bash
camel doctor [options]
```

## Examples

```bash
camel doctor
camel doctor --json
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--json` | Output in JSON Format: the status (OK, WARN or FAIL) of each check |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI