# Grok

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

This component provides dataformat for processing inputs with grok patterns. Grok patterns are used to process unstructured data into structured objects: a `Map<String, Object>` of the captures for one match, a `List` of such Maps for several matches, or no body when nothing matches. With a split, as in the examples below, an input with one match gives a `Map` whose entries are split one by one.

This component is based on the [Java Grok library](https://github.com/thekrakken/java-grok)

-   **Category**: Monitoring
-   **Use it as**: `grok` in `unmarshal` only
-   **Status**: Stable, since Camel 3.0
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/grok.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/grok.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-grok</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-grok-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-grok</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-grok` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (4) | [Message Body](#_generated_body)

## Usage

Extract all IP addresses from input

**Java**

```java
from("direct:in")
    .unmarshal().grok("%{IP:ip}")
    .to("log:out");
```

**XML**

```xml
<route>
  <from uri="direct:in"/>
  <unmarshal><grok pattern="%{IP:ip}"/></unmarshal>
  <to uri="log:out"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:in
      steps:
        - unmarshal:
            grok:
              pattern: "%{IP:ip}"
        - to:
            uri: log:out
```

Parse Apache logs and process only 4xx responses

**Java**

```java
from("file://apacheLogs")
    .unmarshal().grok("%{COMBINEDAPACHELOG}")
    .split(body()).filter(simple("${body[response]} starts with '4'"))
    .to("log:4xx");
```

**XML**

```xml
<route>
  <from uri="file://apacheLogs"/>
  <unmarshal><grok pattern="%{COMBINEDAPACHELOG}"/></unmarshal>
  <split>
    <simple>${body}</simple>
    <filter>
      <simple>${body[response]} starts with '4'</simple>
      <to uri="log:4xx"/>
    </filter>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file://apacheLogs
      steps:
        - unmarshal:
            grok:
              pattern: "%{COMBINEDAPACHELOG}"
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - filter:
                  expression:
                    simple:
                      expression: "${body[response]} starts with '4'"
                  steps:
                    - to:
                        uri: log:4xx
```

### Preregistered patterns

This component comes with preregistered patterns, which are based on Logstash patterns. All [Java Grok Default Patterns](https://github.com/thekrakken/java-grok/tree/master/src/main/resources/patterns/patterns) are preregistered and as such could be used without manual registration.

### Custom patterns

Camel Grok DataFormat supports pluggable patterns, which are auto loaded from Camel Registry. You can register patterns in Java, or as a bean:

_Java-only: registering a custom Grok pattern_

```java
bindToRegistry("myCustomPatternBean", new GrokPattern("FOOBAR", "foo|bar"));

from("direct:in")
    .unmarshal().grok("%{FOOBAR:fooBar}")
    .to("log:out");
```

In XML, you register the custom pattern as a bean:

_XML-only: bean registration_

```xml
<bean name="myCustomPatternBean" type="org.apache.camel.component.grok.GrokPattern">
  <constructors>
    <constructor index="0" value="FOOBAR"/>
    <constructor index="1" value="foo|bar"/>
  </constructors>
</bean>
```

## Grok Data format Options

The Grok dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **pattern** (common) |  | `String` | **Required** The grok pattern to match lines of input. |
| **flattened** (common) | `false` | `Boolean` | Whether to use flattened mode. In flattened mode an exception is thrown when there are multiple pattern matches with the same key. |
| **allowMultipleMatchesPerLine** (common) | `true` | `Boolean` | Whether to allow multiple matches per line. If false, every line of input is matched for the pattern only once. Otherwise the line can be scanned multiple times when a non-terminal pattern is used. |
| **namedOnly** (common) | `false` | `Boolean` | Whether to capture named expressions only or not (i.e. %\\{IP:ip} but not ${IP}). |

## Message Body

The message body at each side of the Grok data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file`, as text | Lines of text, such as a log file: each line is matched with the pattern. |
| **Unmarshal output** | `map`, `list` or `null` | A Map of the captures for one match, a List of such Maps for several, or null when no line matches. The Maps cannot be modified. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).