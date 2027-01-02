# Type-Safe Builders for the Java DSL

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Java DSL has builders with a method for each option of an endpoint, a component, a data format or a language. The Java compiler checks the names of the options, and your IDE completes and explains them.

  
| To configure | Start with | Maven artifact |
| --- | --- | --- |
| an endpoint | `from(kafka("cheese"))` in an `EndpointRouteBuilder`, see [Endpoint DSL](Endpoint-dsl.md) | `camel-endpointdsl` |
| a component | `ComponentsBuilderFactory.kafka()`, see [Component DSL](#_component_dsl) | `camel-componentdsl` |
| a data format | `dataFormat().csv()` in a `RouteBuilder`, see [Data Format DSL](#_data_format_dsl) | none, part of `camel-core-model` |
| an expression of a language | `expression().tokenize()` in a `RouteBuilder`, see [Language DSL](#_language_dsl) | none, part of `camel-core-model` |

Camel generates the builders from the metadata of each component, data format and language, so they have all options. They are for Java only.

## Component DSL

This Kafka component is made with its constructor:

```java
KafkaComponent kafka = new KafkaComponent();
kafka.getConfiguration().setBrokers("localhost:9092");

camelContext.addComponent("kafka", kafka);
```

The same with the `ComponentsBuilderFactory`, which has a builder for each component:

```java
ComponentsBuilderFactory.kafka()
                        .brokers("localhost:9092")
                        .register(camelContext, "kafka");
```

1.  `ComponentsBuilderFactory.kafka()` gives the builder of the Kafka component.
    
2.  `.brokers(...)` sets an option. The method takes a `String`, so it can also be a property placeholder, such as `{{kafka.brokers}}`.
    
3.  `.register(camelContext, "kafka")` adds the component to the Camel context with the name `kafka`. With another name, you can have several Kafka components with different settings.
    

Add this dependency:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-componentdsl</artifactId>
    <version>x.x.x</version>
</dependency>
```

## Data Format DSL

There are three ways to use a data format with an option. The first one makes the data format with its constructor:

_Java-only: creating a CSV data format with its constructor_

```java
public class MyRoutes extends RouteBuilder {
    @Override
    public void configure() {
        CsvDataFormat dataFormat = new CsvDataFormat(); (1)
        dataFormat.setDelimiter("|"); (2)
        from("direct:format")
            .setBody(constant(Map.of("foo", "abc", "bar", 123)))
            .marshal(dataFormat); (3)
    }
}
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>Instantiate the expected data format</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>Configure the data format according to the needs</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td>Use the data format with the expected configuration</td></tr></tbody></table>

The second one uses the methods of `marshal()` and `unmarshal()`. This is the shortest, but these methods have only a few of the options:

_Java-only: simplified marshalling using DataFormatClause utility method_

```java
public class MyRoutes extends RouteBuilder {
    @Override
    public void configure() {
        from("direct:format")
            .setBody(constant(Map.of("foo", "abc", "bar", 123)))
            .marshal()
            .csv(); (1)
    }
}
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>Select the <code>csv</code> data format with the default delimiter</td></tr></tbody></table>

The third one is the Data Format DSL, with a method for each option:

_Java-only: configuring CSV marshalling using the Data Format DSL builder_

```java
public class MyRoutes extends RouteBuilder {
    @Override
    public void configure() {
        from("direct:format")
            .setBody(constant(Map.of("foo", "abc", "bar", 123)))
            .marshal(
                dataFormat() (1)
                    .csv() (2)
                        .delimiter("|") (3)
                    .end() (4)
            );
    }
}
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>Give access to all the supported data formats</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>Select the <code>csv</code> data format</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td>Configure the data format according to the needs</td></tr><tr><td><i class="conum" data-value="4"></i><b>4</b></td><td>Build the data format with the expected configuration</td></tr></tbody></table>

## Language DSL

The same three ways exist for expressions. With the constructor:

_Java-only: creating a tokenizer expression with its constructor_

```java
public class MyRoutes extends RouteBuilder {
    @Override
    public void configure() {
        TokenizerExpression expression = new TokenizerExpression("(\\W+)\\s*"); (1)
        expression.setRegex("true"); (2)
        from("file:data")
            .split(expression) (3)
            .process("processEntry");
    }
}
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>Instantiate the expected expression</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>Configure the expression according to the needs</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td>Use the expression with the expected configuration</td></tr></tbody></table>

With the methods of `split()`, `setBody()`, `setHeader(String)`, `aggregate()` and others, which have only a few of the options:

_Java-only: simplified tokenizer using ExpressionClause utility method_

```java
public class MyRoutes extends RouteBuilder {
    @Override
    public void configure() {
        from("file:data")
            .split()
            .tokenize("(\\W+)\\s*", true) (1)
            .process("processEntry");
    }
}
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>Select the <code>tokenize</code> language with a specific regular expression</td></tr></tbody></table>

With the Language DSL, which has a method for each option:

_Java-only: configuring a tokenizer using the Language DSL builder_

```java
public class MyRoutes extends RouteBuilder {
    @Override
    public void configure() {
        from("file:data")
            .split(
                expression() (1)
                    .tokenize() (2)
                        .token("(\\W+)\\s*") (3)
                        .regex(true) (3)
                    .end()) (4)
                .process("processEntry");
    }
}
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>Give access to all the supported languages</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>Select the <code>tokenize</code> language</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td>Configure the expression according to the needs</td></tr><tr><td><i class="conum" data-value="4"></i><b>4</b></td><td>Build the expression with the expected configuration</td></tr></tbody></table>

A long expression can be made before the route:

_Java-only: pre-creating an expression before the route_

```java
public class MyRoutes extends RouteBuilder {
    @Override
    public void configure() {
        var token = expression().tokenize().token("(\\W+)\\s*").regex(true).end(); (1)

        from("file:data")
            .split(token) (2)
                .process("processEntry");
    }
}
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>Pre create the expression</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>Use the expression in the route</td></tr></tbody></table>