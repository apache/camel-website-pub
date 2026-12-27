# Runtimes and Deployment

A Camel application is a normal Java application. Pick a runtime for it, build it with Maven or Gradle, and deploy it the way you deploy your other Java applications. Camel needs no server of its own.

## Which runtime to choose

The routes are the same on every runtime, and so are most of the `camel.*` options. What differs is what surrounds them.

  
| Runtime | Choose it when | Documentation |
| --- | --- | --- |
| Spring Boot | Your team already uses Spring Boot, or you want its ecosystem: Actuator, Spring Security, Spring Data | [Camel Spring Boot](/camel-spring-boot/latest/) |
| Quarkus | You want a fast start and a small memory footprint, or a native executable | [Camel Quarkus](/camel-quarkus/latest/) |
| Camel Main | You want Camel alone, with few dependencies and no application framework | [Camel Main](../components/4.22.x/others/main.md) |

The [Camel CLI](camel-jbang.md) is a development tool, not a runtime for production. Use it to write and run the routes, and then export them to a project for one of the runtimes above.

## From a route to a project

`camel export` turns route files into a Maven project, for the runtime you choose:

```bash
camel export --runtime=spring-boot --gav=com.foo:acme:1.0-SNAPSHOT
camel export --runtime=quarkus --gav=com.foo:acme:1.0-SNAPSHOT
camel export --runtime=camel-main --gav=com.foo:acme:1.0-SNAPSHOT
```

The project builds with the Maven Wrapper that comes with it (`./mvnw package`), and its `readme.md` tells how to run it and build a container image. See [Export to Maven](camel-jbang-projects.md), or start from a [Maven archetype](camel-maven-archetypes.md).

## Kubernetes

Camel runs on Kubernetes like any other Java application: as a container image, with your own manifests, Helm charts or GitOps pipeline. It needs no operator.

To let the Camel CLI build the image and write the manifests, use `camel kubernetes run` and `camel kubernetes export`, see [Kubernetes](camel-jbang-kubernetes.md).

## Before you go to production

 
| Check | See |
| --- | --- |
| The production profile is on, so an insecure configuration stops the startup | [Profiles](profiles.md) and [Security Policy Enforcement](security-policy.md) |
| Secrets come from a vault, not from a file in the image | [Configuration security using vaults](security.html#_configuration_security_using_vaults) |
| The platform can ask if the application is alive and ready | [Health Checks](health-check.md) |
| Metrics, traces and logs reach your monitoring | [Observability](observability.md) |
| Messages in flight are finished when the application stops | [Graceful Shutdown](graceful-shutdown.md) |
| Failed messages are retried or kept, not lost | [Error Handling](error-handler.md) |
| With several instances, a route that must run only once does so | [Performance and Clustering](performance-and-clustering.md) |