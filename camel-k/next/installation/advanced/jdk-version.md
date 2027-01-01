# Choose your JDK version

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel K requires a JDK to be able to build and properly run a Camel application. From version 2.6.0 onward, we are publishing multiple JDK containers which you can choose if you want to use a different JDK from the default provided.

The list of available container images is published in ([official Docker Apache Camel K page](https://hub.docker.com/r/apache/camel-k/tags)).

## Install Camel K JDK 25 operator

If you want to use a different container image instead of the default (JDK 21), you will need to edit your operator Deployment by replacing the default image with the one you’re choosing. You can use the following script in order to change on the fly the value and install a Camel K JDK 25 based operator:

```bash
kustomize build github.com/apache/camel-k/install/overlays/all-namespaces?ref=v<version> | sed 's#docker.io/apache/camel-k:<version>#docker.io/apache/camel-k:<version>-25-jdk#g' | kubectl apply -f - --server-side -n camel
```

During the build, you should see the version used in the Maven building log traces:

```none
...
camel-k-operator-578585fb59-9d987 camel-k-operator {"level":"info","ts":"2025-01-28T21:25:53Z","logger":"camel-k.maven.build","msg":"Java version: 25.0.1, vendor: Eclipse Adoptium, runtime: /opt/java/openjdk"}
...
```

> **Note**
> the base image used for the Integrations will be a JDK 25 image as well.