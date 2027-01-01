# camel kubernetes delete

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Delete Camel application from Kubernetes. This operation will delete all resources associated to this app, such as: Deployment, Routes, Services, etc. filtering by label "app.kubernetes.io/name=<name>".

Guide: [Camel CLI - Kubernetes Plugin](../camel-jbang-kubernetes.md)

> **Note**
> This command is provided by the `kubernetes` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add kubernetes` adds it ahead of time.

## Usage

```bash
camel kubernetes delete [options]
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--kube-config` | Path to the kube config file to initialize Kubernetes client |  | String |
| `--name` | The integration name. Use this when the name should not get derived otherwise. |  | String |
| `--namespace,-n` | Namespace to use for all operations |  | String |
| `-h,--help` | Display this help and exit |  | boolean |

## See also

-   [camel kubernetes](camel-jbang-kubernetes.md): the command that this command is part of
    
-   [Exit codes and output](../camel-jbang-exit-codes.md): how to tell from a script whether the command worked
    
-   [Command reference](camel-jbang-commands.md): all commands of the Camel CLI