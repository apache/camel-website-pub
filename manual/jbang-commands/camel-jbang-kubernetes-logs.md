# camel kubernetes logs

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Print the logs of a Kubernetes pod

Guide: [Camel CLI - Kubernetes Plugin](../camel-jbang-kubernetes.md)

> **Note**
> This command is provided by the `kubernetes` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add kubernetes` adds it ahead of time.

## Usage

```bash
camel kubernetes logs [options] [<file>]
```

## Arguments

 
| Argument | Description |
| --- | --- |
| `<file>` | The Camel file to get logs from. Integration name is derived from the file name. |

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--container` | Name identifying the pod container to grab the logs from. |  | String |
| `--kube-config` | Path to the kube config file to initialize Kubernetes client |  | String |
| `--label` | Label name and value used as a pod selector. |  | String |
| `--name` | The integration name. Use this when the name should not get derived otherwise. |  | String |
| `--namespace,-n` | Namespace to use for all operations |  | String |
| `--tail` | The number of lines from the end of the logs to show. Defaults to -1 to show all the lines. | \-1 | int |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel kubernetes](camel-jbang-kubernetes.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI