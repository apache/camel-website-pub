# Camel dependencies matrix

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel dependencies matrix      
| Camel K Version | Last release | Default Quarkus Platform | Camel Quarkus | Camel | Branch |
| --- | --- | --- | --- | --- | --- |
| [Next (Pre-release)](../../next/index.md) | 2.12.0 | 3.33.2 | 3.33.1 | 4.18.0 | [main](https://github.com/apache/camel-k) |
| [2.12.x](../../2.12.x/index.md) | 2.12.0 | 3.33.2 | 3.33.1 | 4.18.0 | [release-2.12.x](https://github.com/apache/camel-k/tree/release-2.12.x) |
| [2.11.x](../index.md) | 2.11.1 | 3.33.2 | 3.33.1 | 4.18.0 | [release-2.11.x](https://github.com/apache/camel-k/tree/release-2.11.x) |
> **Note**
> you can use any available Camel Quarkus runtime version. Alternatively you can also build any other Camel runtimes building from a Git hosted repository.

## Other APIs version matrix

Below you can find a list of the main dependencies and APIs used by Camel K and the related compatibility.

Kubernetes and other dependencies      
| Camel K Version | Kubernetes API | Operator Framework API | Knative API | Prometheus Operator | Kustomize version |
| --- | --- | --- | --- | --- | --- |
| [Next (Pre-release)](../../next/index.md) | 0.37.3 | 0.47.1 |  | 0.96.0 | 5.7.1 |
| [2.12.x](../../2.12.x/index.md) | 0.37.2 | 0.47.1 |  | 0.95.2 | 5.7.1 |
| [2.11.x](../index.md) | 0.36.3 | 0.45.0 | 0.50.0 | 0.93.1 | 5.7.1 |