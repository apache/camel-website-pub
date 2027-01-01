# camel kubernetes traits

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

List the traits that configure the Kubernetes manifest, or the options of one trait

Guide: [Camel CLI - Kubernetes Plugin](../camel-jbang-kubernetes.md)

> **Note**
> This command is provided by the `kubernetes` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add kubernetes` adds it ahead of time.

## Usage

```bash
camel kubernetes traits [options] [<trait>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<trait>` | The trait to list the options of |

## Examples

```bash
camel kubernetes traits
camel kubernetes traits ingress
camel kubernetes run * --trait ingress.enabled=true --trait ingress.host=my-app.example.com
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--json` | Output in JSON Format |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel kubernetes](camel-jbang-kubernetes.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI