# DSL

Camel has several _Domain Specific Languages_ (DSL) for creating [Enterprise Integration Patterns](../components/4.22.x/eips/enterprise-integration-patterns.md) or [Routes](routes.md), as listed below:

-   [Java DSL](java-dsl.md): a Java-based DSL using the fluent builder style.
    
-   [XML DSL](../components/4.22.x/others/java-xml-io-dsl.md): an XML-based DSL in Camel XML files only.
    
-   [Spring XML](spring-xml-extensions.md): an XML-based DSL in classic Spring XML files.
    
-   [YAML DSL](../components/4.22.x/others/yaml-dsl.md): for creating routes using YAML format.
    
-   [Rest DSL](rest-dsl.md): a DSL to define REST services using REST verbs.
    
    -   [Rest DSL contract first](rest-dsl-openapi.md): the Rest DSL with an OpenAPI specification (_contract-first_).
        
    
-   [Annotation DSL](bean-integration.md): Use annotations in Java beans.
    

## Which DSL to choose

All the DSLs build the same routes, with the same EIPs and components: pick the one that suits your team and tools. You can also mix them in one application, such as Java beans with routes in YAML.

  
| DSL | Good for | Keep in mind |
| --- | --- | --- |
| [Java DSL](java-dsl.md) | Developers who write Java: the full Java language in the routes (processors, lambdas, beans), type-safe endpoints with the [Endpoint DSL](Endpoint-dsl.md), and code completion and refactoring in the IDE. | The routes are code: they are compiled with the application (the Camel CLI compiles `.java` route files when it loads them). |
| [YAML DSL](../components/4.22.x/others/yaml-dsl.md) | Routes as data, loaded at runtime without compiling, that tools can read and write. A JSON schema validates the routes in the IDE. Kamelets are written in YAML too. | Custom code, such as a processor or a bean, lives in Java classes that the routes refer to. |
| [XML DSL](../components/4.22.x/others/java-xml-io-dsl.md) | Routes as data in XML files (with a `<routes>` or `<camel>` root element), loaded at runtime without compiling, with an XML schema for the IDE. Teams used to XML. | It does not load classic Spring `<beans>` XML files: those need Spring XML. |
| [Spring XML](spring-xml-extensions.md) | Spring applications that already have their routes in a `<camelContext>` of a classic Spring XML file. | It needs Spring. For XML routes without Spring XML files, use the XML DSL. |

## See Also

-   [CamelContext](camelcontext.md) the main entry for Camel is the `CamelContext`
    
-   [Routes](routes.md) for general information about a Camel route
    
-   [RouteBuilder](route-builder.md) for creating routes using the Java DSL style.
    
-   [LambdaRouteBuilder](lambda-route-builder.md) for creating routes using Java lambda style.
    
-   [Endpoint DSL](Endpoint-dsl.md) for creating routes using type-safe Camel endpoints in Java.
    
-   [Component DSL](component-dsl.md) for type-safe Camel components in Java.
    
-   [DataFormat DSL](dataformat-dsl.md) for type-safe Camel data formats in Java.
    
-   [Language DSL](language-dsl.md) for type-safe Camel languages in Java.
    
-   [Java DSL Model Writer](java-dsl-model-writer.md) for writing routes as Java DSL source code.
    
-   [Route Template](route-template.md) for creating reusable route templates.
    
-   [Route Diagram](route-diagram.md) for generating visual route diagrams for documentation purposes.
    
-   [Route Reload](route-reload.md) for hot-reloading routes in a running Camel application.