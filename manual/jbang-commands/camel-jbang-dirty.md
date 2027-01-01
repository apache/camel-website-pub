# camel dirty

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Check if there are dirty files from previous Camel runs that did not terminate gracefully

Guide: [Camel CLI - Configuration](../camel-jbang-configuration.md)

## Usage

```bash
camel dirty [options]
```

## Examples

```bash
camel dirty
camel dirty --clean
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--clean` | Clean dirty files which are no longer in use, and the logs of the previous runs of the integrations (camel log --previous) | false | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI