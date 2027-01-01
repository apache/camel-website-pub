# camel transform dataweave

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Convert DataWeave scripts to DataSonnet format

Guide: [Camel CLI - Data Transformation](../camel-jbang-transforming.md)

## Usage

```bash
camel transform dataweave [options]
```

## Examples

```bash
camel transform dataweave --input=script.dwl --output=script.ds
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--expression,-e` | Inline DataWeave expression to convert |  | String |
| `--include-comments` | Include conversion notes as comments in output | true | boolean |
| `--input,-i` | Input .dwl file or directory containing .dwl files |  | String |
| `--output,-o` | Output .ds file or directory (defaults to stdout) |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel transform](camel-jbang-transform.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI