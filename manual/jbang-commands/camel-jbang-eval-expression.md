# camel eval expression

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Evaluates Camel expression

Guide: [Camel CLI - Data Transformation](../camel-jbang-transforming.md)

## Usage

```bash
camel eval expression [options] [<name>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<name>` | Name or pid of running Camel integration |

## Examples

```bash
camel eval expression --language=simple --template='${body}' --body='Hello World'
camel eval expression myApp --language=simple --template='${header.foo}'
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--body` | Message body (prefix with file: to refer to loading message body from file) |  | String |
| `--camel-version` | To run using a different Camel version than the default version. |  | String |
| `--download` | Whether to allow automatic downloading JAR dependencies (over the internet) | true | boolean |
| `--duration` | How long to keep watching or following, in millis or as a duration such as 30s (default: until Enter is pressed) |  | long |
| `--fresh` | Make sure we use fresh (i.e. non-cached) resources | false | boolean |
| `--header` | Message header (key=value) |  | List |
| `--isolated` | Whether to run evaluation isolated in local process | false | boolean |
| `--json` | Output in JSON Format: the result as {"result": …​}, and an error as the JSON of an error |  | boolean |
| `--language` | Language to use | simple | String |
| `--predicate` | Whether to force evaluating as predicate | false | boolean |
| `--repo,--repos` | Additional maven repositories for download on-demand (Use commas to separate multiple repositories) |  | String |
| `--template` _(required)_ | The template to use for evaluating (prefix with file: to refer to loading template from file) |  | String |
| `--timeout` | Timeout waiting for evaluation to be done, in millis or as a duration such as 30s | 10000 | long |
| `--variable` | Exchange variable (key=value) |  | List |
| `--watch` | Execute periodically and showing output fullscreen |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel eval](camel-jbang-eval.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI