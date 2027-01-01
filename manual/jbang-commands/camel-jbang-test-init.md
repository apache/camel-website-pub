# camel test init

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Creates a new Citrus test

Guide: [Camel CLI - Testing Plugin](../camel-jbang-test.md)

> **Note**
> This command is provided by the `test` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add test` adds it ahead of time.

## Usage

```bash
camel test init [options] <file>
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<file>` _(required)_ | Name of test file (or a github link) |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--directory` | Directory where the files will be created | . | String |
| `--example` | Writes a Citrus test that works, with the route it tests, as the test file: http-server, log, kafka or sql (camel test doc examples describes them). Files that exist are kept unless --force is given |  | String |
| `--force` | Overwrite existing files | false | boolean |
| `--ignore` | What is different each time in the answers of --recording, comma-separated: the path of a value in JSON such as /createdAt or /items/\*/id, or header:Content-Type |  | String |
| `--recording` | Writes a Citrus test that sends the recorded HTTP requests of a folder (camel trace --save --with-reply) and checks the answers, with the recorded answers in the place of the external systems. A test that exists is kept unless --force is given |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel test](camel-jbang-test.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI