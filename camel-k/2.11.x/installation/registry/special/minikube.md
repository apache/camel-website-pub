# Configuring registry on Minikube

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

You can run Camel K integrations on plain Kubernetes using the Minikube cluster creation tool. Follow the instructions in the [official doc](https://github.com/kubernetes/minikube#installation) for the installation.

Start a new instance of Minikube using the command:

```none
minikube start
```

Minikube provides a simple embedded local container registry that it makes the default choice for local development and demo purposes. After the startup process is completed, you need to **enable the `registry` addon**:

```none
minikube addons enable registry
```

Alternatively, you can also start an instance with the `registry` addon in one command:

```none
minikube start --addons registry
```

Once the registry is available, you can get the internal IP:

```none
$ kubectl -n kube-system get service registry -o jsonpath='{.spec.clusterIP}'
10.102.190.238
```

And populate properly the environment variables:

```none
REGISTRY_INSECURE: true
REGISTRY_ADDRESS: 10.102.190.238
```

You can also provide those configuration in the Camel K configmap:

```none
kubectl create configmap camel-k-operator-configmap-configuration \
  --from-literal=REGISTRY_ADDRESS="10.102.190.238" \
  --from-literal=REGISTRY_INSECURE="true" \
  -n camel-k
```