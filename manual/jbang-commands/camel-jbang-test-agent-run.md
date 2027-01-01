# camel test agent run

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Runs tests on the agent server

Guide: [Camel CLI - Testing Plugin](../camel-jbang-test.md)

> **Note**
> This command is provided by the `test` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add test` adds it ahead of time.

## Usage

```bash
camel test agent run [options] [<file>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<file>` | Path to the test file (or a github link) |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--async` | Run the tests asynchronously and poll the agent for the test results (see --polling-interval). |  | boolean |
| `--background` | When enabled the command is not blocking for the test result response. |  | boolean |
| `--dep` | Set of additional Maven dependencies that should be loaded with the agent. |  | List |
| `--engine` | Name of the test engine that is used to run tests. One of junit, junit-jupiter, junit4, testng, cucumber |  | String |
| `--includes` | Includes test name pattern. |  | List |
| `--modules` | Comma delimited list of additional Citrus modules that should be loaded with the agent. |  | String |
| `--packages` | Test package name to include in the test run. |  | List |
| `--polling-interval` | Interval used to poll for test results. Only used in asynchronous test execution mode. | 2000 | String |
| `--port` | Server port to connect to. |  | String |
| `--property` | Default System property to set before the test run. |  | List |
| `--reset` | Should the test engine reset the suite state for each run. | true | String |
| `--test-jar` | Path to a Java archive that holds tests to run. |  | String |
| `--timeout` | Http request timeout. | 60000 | String |
| `--url` | Server endpoint URL to connect to. |  | String |
| `--verbose` | Should the test engine print verbose test summary information. | true | String |
| `--work-directory` | The working directory used by the file based test engines to load file resources from. |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel test agent](camel-jbang-test-agent.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI