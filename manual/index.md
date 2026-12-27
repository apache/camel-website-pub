# User Manual Index

Index of Apache Camel user manual pages.

# Apache Camel user manual

Apache Camel™ is an open source integration framework based on the known [Enterprise Integration Patterns](../components/4.22.x/eips/enterprise-integration-patterns.md). You write routes in Java, YAML or XML, and connect them to other systems with the [components](../components/4.22.x/index.md) of Camel.

New to Camel? Read [What is Camel?](faq/what-is-camel.md), then follow [Getting started](getting-started.md).

## Getting started

-   [Getting started](getting-started.md): install the Camel CLI and run your first route, on your own or with an AI coding assistant.
    
-   [Getting Started with Apache Camel](../camel-core/getting-started/index.md): a longer guide that explains the concepts step by step.
    
-   [Examples](examples.md) and [What are the dependencies?](what-are-the-dependencies.md)
    

## Tools

-   [Camel CLI](camel-jbang.md): create, run, test, debug and export integrations from the command line.
    
-   [Camel TUI](camel-jbang-tui.md): edit, run and observe integrations in the terminal.
    
-   [Camel Maven Plugin](camel-maven-plugin.md), [Camel Developer Console](camel-console.md) and [Camel Catalog](camel-catalog.md).
    

## AI

-   [AI components](../components/4.22.x/ai-summary.md) and [AI patterns](../components/next/eips/ai-patterns.md) to use large language models in your routes.
    
-   [Governed AI Agents](governed-ai-agents.md): control which tools an AI agent may call.
    
-   [Camel CLI MCP Server](camel-jbang-mcp.md): give an AI coding assistant knowledge of Camel.
    
-   [AI tools of the Camel CLI](camel-jbang-ai.md) and [ways to use AI in the Camel TUI](camel-jbang-tui-ai-ways.md).
    

## Routes and DSLs

-   [Camel Domain Specific Language](dsl.md) and [Routes](routes.md)
    
-   [Java DSL](java-dsl.md), [YAML DSL](../components/4.22.x/others/yaml-dsl.md) and [XML DSL](../components/4.22.x/others/java-xml-io-dsl.md)
    
-   [Rest DSL](rest-dsl.md), [Route templates](route-template.md) and [Route configuration](route-configuration.md)
    
-   [Expressions](expression.md), [Predicates](predicate.md) and [Languages](languages.md)
    

## Architecture

[Architecture](architecture.md) explains the main concepts of Camel and how they fit together:

-   Core concepts: [CamelContext](camelcontext.md), [Endpoints](endpoint.md), [Components](component.md), [Processors](processor.md), [Exchange](exchange.md) and [Type Converter](type-converter.md).
    
-   Routing and error handling: [Error Handler](error-handler.md), [Exception Clause](exception-clause.md) and [Stream caching](stream-caching.md).
    
-   Beans and Java: [Bean Integration](bean-integration.md) and [ProducerTemplate](producertemplate.md).
    
-   Route lifecycle and control: [RouteController](route-controller.md), [RoutePolicy](route-policy.md) and [Graceful Shutdown](graceful-shutdown.md).
    
-   Configuration: [Property placeholders](using-propertyplaceholder.md) and [Variables](variables.md).
    
-   Observability and management: [JMX](jmx.md), [Health Checks](health-check.md) and [Tracer](tracer.md).
    
-   Performance and threading: [Threading Model](threading-model.md) and [Virtual Threads](virtual-threads.md).
    

## Testing

-   [Testing](testing.md) your routes, with [Test Infra](test-infra.md) for external services and [AdviceWith](advice-with.md) to change routes in a test.
    

## Security

-   [Security](security.md) features of Camel, and the [Security Model](security-model.md) for what Camel trusts.
    

## Migration and upgrade

-   [Camel 4.x Upgrade Guide](camel-4x-upgrade-guide.md) with the notes for each release, and the [other migration and upgrade guides](migration-and-upgrade.md).
    
-   [Camel Upgrade Recipes](camel-upgrade-recipes-tool.md) to update a project automatically.
    

## Reference

-   [Components](../components/4.22.x/index.md), [Data Formats](../components/4.22.x/dataformats/index.md), [Languages](../components/4.22.x/languages/index.md) and [EIP Patterns](../components/4.22.x/eips/enterprise-integration-patterns.md)
    
-   [FAQ](faq/index.md)
    

## Contributing

-   [Building Camel from source](../camel-core/contributing/building.md), [Writing Components](writing-components.md) and [Improving the Documentation](improving-the-documentation.md)
    
-   [Legal Notice](https://github.com/apache/camel/blob/main/NOTICE.txt)