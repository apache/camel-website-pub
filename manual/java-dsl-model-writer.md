# Java DSL Model Writer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel can write routes as Java source code. To convert your own files, use the Camel CLI. This page is for authors of tools, who want to do the same in Java.

## With the Camel CLI

```bash
camel transform route --format=java orders.camel.xml
```

This makes a complete class, with the imports, and says what it could not convert. See [Transforming to Java](camel-jbang-transforming.md#_transforming_to_java).

## In Java

The class `JavaDslModelWriter` is in `camel-java-io`. This example reads a file with the XML parser of `camel-xml-io`, and writes each route:

_Java-only: convert the routes of an XML file to Java DSL_

```java
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;

import org.apache.camel.java.out.JavaDslModelWriter;
import org.apache.camel.model.RouteDefinition;
import org.apache.camel.model.RoutesDefinition;
import org.apache.camel.xml.in.ModelParser;

public class XmlToJava {

    public static void main(String[] args) throws Exception {
        try (InputStream in = Files.newInputStream(Path.of("orders.camel.xml"))) {
            RoutesDefinition routes = new ModelParser(in, "http://camel.apache.org/schema/xml-io")
                    .parseRoutesDefinition().orElseThrow();

            JavaDslModelWriter writer = new JavaDslModelWriter();
            for (RouteDefinition route : routes.getRoutes()) {
                System.out.println(writer.writeRouteDefinition(route));
            }
        }
    }
}
```

With this `orders.camel.xml`:

```xml
<routes>
  <route id="orders">
    <from uri="file:orders"/>
    <filter>
      <simple>${header.CamelFileName} ends with '.json'</simple>
      <to uri="jms:queue:orders"/>
    </filter>
    <log message="Done: ${header.CamelFileName}"/>
  </route>
</routes>
```

the program prints:

```java
from("file:orders")
    .routeId("orders")
    .filter(simple("${header.CamelFileName} ends with '.json'"))
        .to("jms:queue:orders")
    .end()
    .log("Done: ${header.CamelFileName}");
```

The result has no `import` lines and no class around it: your tool puts it in the `configure` method of a `RouteBuilder`.

When you have a running CamelContext, `PluginHelper.getModelToJavaDumper(camelContext)` gives the same for its routes, with the method `dumpModelAsJava`.

## What It Can Write

Each method returns the Java code as a `String`:

 
| Method | Result starts with |
| --- | --- |
| `writeRouteDefinition` | `from("...")` |
| `writeRest` | `rest("...")` |
| `writeRestConfiguration` | `restConfiguration()` |
| `writeRouteTemplate` | `routeTemplate("...")` |
| `writeTemplatedRoute` | `templatedRoute("...")` |
| `writeRouteConfiguration` | `routeConfiguration("...")`, for a `RouteConfigurationBuilder`, with its error handler |
| `writeTransformer` | `transformer()` |
| `writeValidator` | `validator()` |

The routes can have all EIPs, expressions, data formats and load balancers.

## What Is Missing

Two kinds are written without their most important part, and there is no error:

-   A transformer with a data format (`DataFormatTransformerDefinition`) has no data format.
    
-   A validator with a predicate (`PredicateValidatorDefinition`) has no predicate.
    

## How It Is Made

For those who work on Camel itself. There are two classes:

-   `JavaDslModelWriterSupport` — hand-written base class with top-level entry methods (`writeRest`, `writeRouteTemplate`, `writeRouteConfiguration`, etc.) and rendering helpers for expressions, data formats, error handlers, and special constructs.
    
-   `JavaDslModelWriter` — generated subclass (via `camel-package-maven-plugin`) that provides `writeRouteDefinition` and the `doWrite*` methods for every model definition, writing attributes and child elements using the support class helpers.
    

This split allows the generated code to handle the bulk of attribute/child rendering while the support class controls the overall structure and handles constructs that need custom DSL mapping (template parameters, error handler chaining, transformer/validator builders, etc.).