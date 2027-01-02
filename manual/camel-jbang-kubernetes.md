# Camel CLI - Kubernetes Plugin

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

You have Camel routes that run with `camel run`, and you want them running on Kubernetes. The Kubernetes plugin builds a Spring Boot, Quarkus or Camel Main application from your route files, packages it as a container image, and deploys it to the cluster — in one command, or as a Maven project you hand over to your CI/CD pipeline.

> **Tip**
> Do you have a Spring Boot or Quarkus project already? See [Kubernetes with Spring Boot and Quarkus](kubernetes.md).

Prerequisites: [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl) installed and connected to a cluster (remote, [Kind](https://kind.sigs.k8s.io/docs/user/quick-start/), or [Minikube](https://minikube.sigs.k8s.io/docs/start/)).

The `camel kubernetes` commands (or `camel k8s` for short) are provided by the `kubernetes` plugin. The Camel CLI launcher, as the installer script installs it, has the plugin built in, and a Camel CLI installed with JBang adds it the first time you run `camel kubernetes`.

![camel kubernetes export turns the route files into a Maven project with Eclipse JKube (pom.xml, src/main/jkube) that builds the image and deploys it to a Kubernetes cluster as a Deployment and a Service; camel kubernetes run does all these steps in one command. Plain camel export makes a project for Camel Main, Spring Boot or Quarkus instead](_images/camel-cli-export-flow.svg)

 
| Command | What it does |
| --- | --- |
| `camel kubernetes run` | Export, build the image, push it, and deploy to the cluster in one step |
| `camel kubernetes export` | Export a Maven project that builds the image and deploys it, for your CI/CD pipeline |
| `camel kubernetes logs` | Stream the logs of a deployed application |
| `camel kubernetes delete` | Delete a deployed application and all its resources |
| `camel kubernetes traits` | List the traits that configure the manifest, or the options of one trait |

All commands take `--namespace` (`-n`) and `--kube-config`, the kube config file to connect with (by default the one `kubectl` uses: `KUBECONFIG` or `~/.kube/config`):

```bash
camel kubernetes delete --name=my-app -n staging --kube-config=$HOME/.kube/staging-config
```

> **Tip**
> Run `camel kubernetes --help` to see all subcommands, and see the [camel kubernetes](jbang-commands/camel-jbang-kubernetes.md) command reference.

## Run on Kubernetes in one step

Given the routes of your application in the current folder:

```bash
camel kubernetes run * --runtime=spring-boot --name=my-app
```

This exports a Spring Boot project named `my-app`, builds the container image, pushes it, and deploys it to the cluster `kubectl` is connected to. The runtime is one of `spring-boot`, `quarkus` (the default), or `main`.

To build a WAR image for an external Tomcat deployment, use `camel kubernetes export` with `--runtime=spring-boot --packaging=war`. The base image is Tomcat 11.

The WAR is assembled as `ROOT.war` in the Tomcat image’s `webapps` directory, with the `jib` or the `docker` image builder, as any other image.

```bash
camel kubernetes export * --runtime=spring-boot --packaging=war --name=my-app
```

Minikube and OpenShift are detected, and the image build and registry are configured for them. Use `--cluster-type` to set the cluster type explicitly (for example `--cluster-type=kind`, which is not detected), skipping auto-detection while still applying the cluster-specific defaults. The image options you set yourself, such as `--image-builder` and `--image-push`, are kept. For any other cluster, tell the plugin where to push the image:

```bash
camel kubernetes run * --runtime=spring-boot --image-registry=quay.io --image-group=my-team
```

Useful options of `run`:

 
| Option | Description |
| --- | --- |
| `--namespace` | The namespace to deploy to (default: the current namespace of `kubectl`). |
| `--name` | The application name, used for the image, the Deployment and all resources. Set it explicitly, otherwise it is derived from the files given. |
| `--wait` | Wait for the deployment to become ready. |
| `--logs` | Print the logs once the application has started. |
| `--disable-auto` | Do not detect the cluster type (Minikube, OpenShift), and do not apply the cluster-specific defaults. |
| `--image-build` | Build the container image (default `true`). With `--image-build=false`, the image that `--image` names must exist already, such as one your CI/CD pipeline built (add `--image-push=false`). |
| `--output` | Print the generated manifest (`yaml` or `json`) instead of deploying it. |
| `--dev` | Redeploy on every change of the route files (see below). |
| `--quiet` | Print only errors of the build and the deployment. |
| `--verbose` | Show the output of the Maven build and the deployment. |

### Develop against the cluster with `--dev`

Watch the route files and rebuild and redeploy on every change:

```bash
camel kubernetes run * --runtime=spring-boot --dev
```

Stop the command (`Ctrl+C`) to end dev mode: the deployment is removed when the command stops. Add `--cleanup=false` to keep it running in the cluster.

> **Note**
> On macOS, the file watch mechanism is slower due to limited native file operations for Java processes.

## Export a Maven project

For a real deployment pipeline you want the project in source control. `export` writes a regular Maven project with the Kubernetes manifest included:

```bash
camel kubernetes export * --runtime=spring-boot --name=my-app --dir=../my-app
```

The project uses the [Eclipse JKube](https://eclipse.dev/jkube/) Maven plugin for all supported runtimes. The `package` phase builds the container image, generates the Kubernetes manifest (`target/kubernetes/kubernetes.yml`: Deployment, Service, ConfigMaps, …​) and pushes the image. Deploy it with:

```bash
cd ../my-app
./mvnw package k8s:deploy
```

For `--runtime=spring-boot --packaging=war`, the generated Maven project is packaged as a WAR and the JKube image assembly copies it to `ROOT.war` in the Tomcat 11 image’s `webapps` directory. You can override the default image with `--base-image` when exporting, provided the image is compatible with the selected Servlet API and has the standard Tomcat installation layout.

For example:

```bash
camel kubernetes export * --runtime=spring-boot --packaging=war \
    --gav=com.example:my-app:1.0.0 --dir=../my-app
```

A `*.jkube.yaml` (or `*.jkube.yml`) file among the files to export is a JKube resource fragment, which JKube merges into the manifest it generates. The export puts it in `src/main/jkube` by its file name, without the `.jkube` part, also when it is given with a path: `k8s/deployment.jkube.yaml` becomes `src/main/jkube/deployment.yaml`.

`export` takes the same options as `run` for the image, the configuration and the manifest, so the project deploys the same way `camel kubernetes run` would.

> **Tip**
> Run `camel kubernetes export --help` for all options, including the options inherited from `camel export` (Camel and Spring Boot versions, `--gav`, `--dep`, and so on). See [Export to Maven](camel-jbang-projects.md) for those.

## Container image

By default the image is built with [Jib](https://github.com/GoogleContainerTools/jib), which needs no Docker daemon, from the `eclipse-temurin` base image of your Java version (`mirror.gcr.io/library/eclipse-temurin:<java-version>`).

 
| Option | Description |
| --- | --- |
| `--image-registry` | The registry to push the image to, such as `quay.io` or `kind` for a local Kind cluster. |
| `--image-group` | The group (organization or project) in the registry. |
| `--image` | The full name of the image, such as `quay.io/my-team/my-app:1.0`, instead of one made of the registry, the group and the name. To deploy an image that was built elsewhere (for instance by your CI/CD pipeline), add `--image-build=false --image-push=false` to `camel kubernetes run`. |
| `--image-builder` | How to build the image: `jib` (default) or `docker` (the default on Minikube). On OpenShift the image is always built with `docker`, see [Deploy to OpenShift](#_deploy_to_openshift). |
| `--base-image` | The base image to build from (default `mirror.gcr.io/library/eclipse-temurin:<java-version>`, or a Tomcat image for a WAR). |
| `--image-platform` | The target platforms of the image, such as `linux/amd64,linux/arm64`. |
| `--image-push` | Whether to push the image (default `true`). |
| `--registry-mirror` | A registry mirror to pull the base image from. |

## Configuration

Your `application.properties` is exported with the routes. Set or override properties when deploying:

```bash
camel kubernetes run * --property my-key=my-val
camel kubernetes run * --property file:/some/directory/file.properties
```

Use a [profile](camel-jbang-running.md#_using_profiles) to pick `application-<profile>.properties`:

```bash
camel kubernetes run * --profile=prod
```

### Properties from ConfigMaps and Secrets

Keep cluster-specific configuration and credentials in the cluster. `--config` mounts a ConfigMap or Secret as properties files that Camel reads for its property placeholders:

```bash
camel kubernetes run * --config configmap:my-app-config
camel kubernetes run * --config configmap:my-app-config/app.properties
camel kubernetes run * --config secret:my-credentials
```

Each key becomes a file, mounted under `/etc/camel/conf.d/_configmaps/<name>/<key>` (or `/etc/camel/conf.d/_secrets/<name>/<key>`).

### Other files

`--resource` mounts any file (text or binary) from a ConfigMap or Secret, without reading it as properties. Syntax: `[configmap|secret]:name[/key][@path]`:

```bash
camel kubernetes run * --resource configmap:my-data
camel kubernetes run * --resource configmap:my-data/config.xml@/etc/my-config.xml
```

The default location is `/etc/camel/resources.d/_configmaps/<name>/<key>` (or `_secrets`); `@path` overrides it.

### Environment variables and volumes

```bash
camel kubernetes run * --env MY_ENV=foo --env OTHER_ENV=bar
camel kubernetes run * --volume my-pvc:/container/path
```

## Health probes

The application serves the health checks on the management port (`9876`), and the Deployment gets probes for them:

   
| Runtime | Startup | Liveness | Readiness |
| --- | --- | --- | --- |
| Camel Main (from 4.25) | `/observe/health/live` | `/observe/health/live` | `/observe/health/ready` |
| Quarkus | `/observe/health/started` | `/observe/health/live` | `/observe/health/ready` |
| Spring Boot | none | `/observe/health/liveness` | `/observe/health/readiness` |

They include the state of Camel: when a route is down, the pod is not ready. It is not restarted, but it gets no requests for its other routes either.

The metrics are at `/observe/metrics`. They come from `camel-observability-services`, which `camel kubernetes run` always adds. With `camel kubernetes export`, add `--observe`. With the Prometheus Operator in the cluster, `--trait prometheus.enabled=true` creates a `PodMonitor` for them (see [Kubernetes Plugin Advanced Options](camel-jbang-kubernetes-advanced.md#_prometheus_trait)).

## Exposing HTTP endpoints

When your routes consume HTTP (such as `platform-http` or the REST DSL), a Service is generated for the container port (`8080`) on service port `80`. To reach the application from outside the cluster, change the Service type or add an Ingress:

```bash
camel kubernetes run * --trait service.type=LoadBalancer
camel kubernetes run * --trait ingress.enabled=true --trait ingress.host=my-app.example.com
```

On OpenShift, use a Route instead (see [Deploy to OpenShift](#_deploy_to_openshift)). All Service, Ingress and Route settings are listed in [Kubernetes Plugin Advanced Options](camel-jbang-kubernetes-advanced.md).

## CPU and memory

Set the resource requests and limits of the container:

```bash
camel kubernetes run * --trait container.request-memory=256Mi \
    --trait container.limit-memory=512Mi --trait container.request-cpu=0.5
```

## Labels and annotations

Resources get the label `app.kubernetes.io/name` with the application name. Add your own:

```bash
camel kubernetes run * --label env=staging --annotation project.team=camel-experts
```

## Service account

Run the application with a specific service account, for instance one allowed to read Secrets:

```bash
camel kubernetes run * --service-account=my-app
```

## Show logs

Stream the logs of a deployed application:

```bash
camel kubernetes logs --name=my-app
camel kubernetes logs my-route.camel.yaml --tail=100
camel kubernetes logs --name=my-app --container=my-sidecar
```

The pod is found by the label `app.kubernetes.io/name=<name>`; the name is derived from the file when you give one instead of `--name`. `--label` selects the pod by another label (`key=value`), `--container` reads the log of another container of the pod, and `--tail` shows only the last lines.

## Delete deployments

Remove the application and all its resources:

```bash
camel kubernetes delete --name=my-app
```

## Deploy to OpenShift

Use `--cluster-type=openshift` (detected automatically by `run`) to build and deploy with the JKube OpenShift plugin. The image is built in the cluster with the docker build strategy of OpenShift, and pushed to the internal registry (`image-registry.openshift-image-registry.svc:5000`):

```bash
camel kubernetes export * --runtime=spring-boot --cluster-type=openshift
```

Deploy the exported project with `./mvnw package oc:deploy`.

> **Note**
> On OpenShift the plugin always uses the `docker` image builder: `--image-builder=jib` is replaced (the command prints `OpenShift forcing --image-builder=docker`).

> **Tip**
> Set `--image-group` to your OpenShift project (namespace), since it is part of the image coordinates: `image-registry.openshift-image-registry.svc:5000/<project>/<name>:<tag>`. `run` uses the current namespace when it detects OpenShift.

## Minikube

Quick start for local development with Minikube:

```bash
minikube start --addons registry --driver=docker
eval $(minikube -p minikube docker-env)
camel kubernetes run * --runtime=spring-boot
```

On Minikube the image is built with Docker straight into the Minikube Docker daemon, so nothing is pushed (unless you set `--image-push`). If you set another `--image-builder`, such as `jib`, the image is pushed as on any other cluster. Minikube is only detected when its Docker environment is active (`eval $(minikube docker-env)`); with `--cluster-type=minikube`, `run` prints a hint when it is not.

## Troubleshooting

-   Add `--verbose` to `camel kubernetes run` to see the Maven build and deployment output.
    
-   `run` exports the project to `.camel-jbang-run/<name>`; look at the generated `pom.xml` and `src/main/jkube` there.
    
-   If building the image or deploying fails on a local cluster, try `--disable-auto` to switch off the cluster detection.
    
-   Building for several platforms (`--image-platform`) needs Docker set up for [multi-platform builds](https://docs.docker.com/build/building/multi-platform/#build-multi-platform-images).
    

## Advanced options

`camel kubernetes traits` lists the traits, and `camel kubernetes traits <trait>` the options of one trait.

[Kubernetes Plugin Advanced Options](camel-jbang-kubernetes-advanced.md) covers the trait options: the full container, Service, Ingress and OpenShift Route settings, running as a CronJob, Knative serving and eventing, the Jolokia port, Prometheus metrics, mounts, and OpenAPI specs from ConfigMaps.