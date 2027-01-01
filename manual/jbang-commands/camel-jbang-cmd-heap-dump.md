# camel cmd heap-dump

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Write a heap dump (.hprof) file for deep memory analysis

Guide: [Camel CLI - Diagnostics](../camel-jbang-diagnostics.md)

## Usage

```bash
camel cmd heap-dump [options] [<name>]
```

The .hprof file can be analyzed with tools like Eclipse MAT, VisualVM, or jhat.

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel cmd heap-dump
camel cmd heap-dump --dump-name=mydump
camel cmd heap-dump --dump-name=mydump --live=false
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--dump-name` | File name for the heap dump (without .hprof extension) |  | String |
| `--json` | Output in JSON Format |  | boolean |
| `--live` | Whether to dump only live objects | true | boolean |
| `--timeout` | How long to wait for the heap dump to be written, in millis or as a duration such as 2m | 60000 | long |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel cmd](camel-jbang-cmd.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI