# Runtimes and Deployment

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A Camel application is a normal Java application. Pick a runtime for it, build it with Maven or Gradle, and deploy it the way you deploy your other Java applications. Camel needs no server of its own.

## Which runtime to choose

The routes are the same on every runtime, and so are most of the `camel.*` options. What differs is what surrounds them.

  
| Runtime | Choose it when | Documentation |
| --- | --- | --- |
| Spring Boot | Your team already uses Spring Boot, or you want its ecosystem: Actuator, Spring Security, Spring Data | [Camel Spring Boot](/camel-spring-boot/latest/) |
| Quarkus | You want a fast start and a small memory footprint, or a native executable | [Camel Quarkus](/camel-quarkus/latest/) |
| Camel Main | You want Camel alone, with few dependencies and no application framework | [Camel Main](camel-main.md) |

The [Camel CLI](camel-jbang.md) is a development tool, not a runtime for production. Use it to write and run the routes, and then export them to a project for one of the runtimes above.

## From a route to a project

`camel export` turns route files into a Maven project, for the runtime you choose:

```bash
camel export . --runtime=spring-boot --gav=com.foo:acme:1.0-SNAPSHOT --dir=../acme
camel export . --runtime=quarkus --gav=com.foo:acme:1.0-SNAPSHOT --dir=../acme
camel export . --runtime=camel-main --gav=com.foo:acme:1.0-SNAPSHOT --dir=../acme
```

The project builds with the Maven Wrapper that comes with it (`./mvnw package`), and its `readme.md` tells how to run it and build a container image. See [Export to Maven](camel-jbang-projects.md), or start from a [Maven archetype](camel-maven-archetypes.md).

## Kubernetes

Camel runs on Kubernetes like any other Java application: as a container image, with your own manifests, Helm charts or GitOps pipeline. It needs no operator. See [Kubernetes with Spring Boot and Quarkus](kubernetes.md) for the image, a complete Deployment, and how to stop without losing work.

To let the Camel CLI build the image and write the manifests, use `camel kubernetes run` and `camel kubernetes export`, see [Kubernetes](camel-jbang-kubernetes.md).

## Before you go to production

[Going to Production](production.md) is a checklist with the settings for each point: the production profile, a shutdown that loses no messages, health probes, failed messages, timeouts, memory, several instances, alerts and internal endpoints.