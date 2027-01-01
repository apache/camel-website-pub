# User Manual Index

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Index of Apache Camel user manual pages.

# Apache Camel user manual

Apache Camel™ is an open source integration framework based on the known [Enterprise Integration Patterns](../components/4.22.x/eips/enterprise-integration-patterns.md). You write routes in Java, YAML or XML, and connect them to other systems with the [components](../components/4.22.x/index.md) of Camel.

 
| You want to | Start with |
| --- | --- |
| Try Camel in a few minutes | [Getting Started](getting-started.md) |
| Know if Camel fits your project | [What is Camel?](/what-is-apache-camel/) |
| Connect to a system, such as Kafka or a database | [Components](../components/4.22.x/index.md) |
| Build integrations with an AI assistant, or let AI agents use your routes | [AI](ai.md) |
| Take an application to production | [Runtimes and Deployment](runtimes-and-deployment.md) |
| Upgrade to a newer Camel version | [Upgrading](migration-and-upgrade.md) |

The manual has the same parts as the menu on the left:

## Learn

-   [Getting Started](getting-started.md): install the Camel CLI and run your first route, on your own or with an AI coding assistant.
    
-   [Your First Maven Project](first-maven-project.md): a longer guide, which explains the concepts step by step.
    
-   [Core Concepts](architecture.md): [CamelContext](camelcontext.md), [Component](component.md), [Endpoint](endpoint.md), [Exchange](exchange.md) and [Processor](processor.md).
    
-   [Examples](examples.md) and [What are the dependencies?](what-are-the-dependencies.md)
    

## Build

-   [Routes and DSLs](dsl.md): write routes in the [Java](java-dsl.md), [YAML](../components/4.22.x/others/yaml-dsl.md) or [XML](../components/4.22.x/others/java-xml-io-dsl.md) DSL, with [expressions](expression.md) and [route templates](route-template.md).
    
-   [REST APIs](rest-dsl.md): define REST services, also from an [OpenAPI](rest-dsl-openapi.md) contract.
    
-   [Enterprise Integration Patterns](../components/4.22.x/eips/enterprise-integration-patterns.md): the steps of a route, such as [Choice](../components/4.22.x/eips/choice-eip.md), [Split](../components/4.22.x/eips/split-eip.md) and [Aggregate](../components/4.22.x/eips/aggregate-eip.md).
    
-   [Messages and Data Transformation](message-transformation.md): convert and transform what is in a message.
    
-   [Beans and Java](bean-integration.md): call your own Java code, and use Camel from it with a [ProducerTemplate](producertemplate.md).
    
-   [Error Handling](error-handler.md): retry, redirect or handle messages that fail, with the [Exception Clause](exception-clause.md).
    
-   [Configuration](configuration.md): [property placeholders](using-propertyplaceholder.md), [profiles](profiles.md) and options.
    
-   [AI](ai.md): call LLMs from routes, and offer routes to AI agents.
    
-   [Testing](testing.md): test routes, with [Test Infra](test-infra.md) for external services.
    

## Run

-   [Runtimes and Deployment](runtimes-and-deployment.md): Camel Main, Spring Boot, Quarkus and [Kubernetes](camel-jbang-kubernetes.md).
    
-   [Route Lifecycle](lifecycle.md): start, stop and reload routes, with [Graceful Shutdown](graceful-shutdown.md).
    
-   [Observability](observability.md): [health checks](health-check.md), metrics, traces, logs and [JMX](jmx.md).
    
-   [Performance and Clustering](performance-and-clustering.md): threads, [virtual threads](virtual-threads.md) and more than one instance.
    
-   [Security](security.md): the security features of Camel, and the [Security Model](security-model.md) for what Camel trusts.
    

## Tools

-   [Camel CLI](camel-jbang.md): create, run, test, debug and export integrations from the command line.
    
-   [Camel TUI](camel-jbang-tui.md): edit, run and observe integrations in the terminal.
    
-   [Camel Maven Plugin](camel-maven-plugin.md), [Camel Developer Console](camel-console.md) and [Camel Catalog](camel-catalog.md).
    

## More

-   [Upgrading](migration-and-upgrade.md): the [Camel 4.x Upgrade Guide](camel-4x-upgrade-guide.md) with the notes for each release, and [Camel Upgrade Recipes](camel-upgrade-recipes-tool.md) to update a project automatically.
    
-   [Extending Camel](extending-camel.md): extension points, and [Writing Components](writing-components.md).
    
-   [Contributing](contributing.md): report a bug, [build Camel from source](building.md), or [improve the documentation](improving-the-documentation.md).
    
-   [Reference](reference.md): components, data formats, languages, EIPs, commands and API documentation.
    
-   [Legal Notice](https://github.com/apache/camel/blob/main/NOTICE.txt)