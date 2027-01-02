# Endpoints and URIs

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

An _endpoint_ is one place that a route reads messages from or sends messages to: a directory, a queue, a topic, a web address. You write it as a URI:

![The endpoint URI file:data/inbox?delay=5000 has three parts: the scheme file selects the File component, the context path data/inbox is the directory to read, and the query has the option delay=5000](_images/endpoint-uri-syntax.svg)

This route reads from one endpoint and sends to another one:

**Java**

```java
from("file:data/inbox?delay=5000")
    .to("kafka:orders?brokers=localhost:9092&clientId=shop");
```

**XML**

```xml
<route>
    <from uri="file:data/inbox?delay=5000"/>
    <to uri="kafka:orders?brokers=localhost:9092&amp;clientId=shop"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:data/inbox
      parameters:
        delay: 5000
      steps:
        - to:
            uri: kafka:orders
            parameters:
              brokers: localhost:9092
              clientId: shop
```

In YAML, the options go under `parameters`, one on each line. In Java, the [Endpoint DSL](Endpoint-dsl.md) has a method for each option.

The address can also depend on the message. See [To D](../components/4.22.x/eips/toD-eip.md).

## Find the options

The page of each [component](../components/4.22.x/index.md) has a table of its options. The Camel CLI shows the same in the terminal:

```bash
camel doc kafka
camel doc kafka --filter=group
```

Camel checks the options when it starts. A typing error stops the application, so it does not go unnoticed:

```text
Failed to resolve endpoint: timer://x?periode=5s due to: There are 1 parameters
that couldn't be set on the endpoint. [...] Unknown parameters=[{periode=5s}]
```

## Times

Options such as `period` and `delay` are in milliseconds. Write a longer time with units: `period=45m` and not `period=2700000`.

  
| Unit | Write | Example |
| --- | --- | --- |
| Days | `d`, `day`, `days` | `1d` |
| Hours | `h`, `hour`, `hours` | `1h15m` |
| Minutes | `m`, `min`, `mins`, `minute`, `minutes` | `45m` |
| Seconds | `s`, `sec`, `secs`, `second`, `seconds` | `2h30s` |
| Milliseconds | `ms`, `milli`, `millis`, or no unit | `500ms` |

There is no space between the number and the unit, and no decimals: `1m30s` and not `1.5m`.

> **Note**
> `d`, `day`, `days`, `min`, `mins`, `sec`, `secs`, `ms`, `milli` and `millis` need Camel 4.24 or newer.

## Beans

Some options need an object, such as a filter, a sorter or a connection factory. The value then starts with `#`:

 
| Value | Which bean |
| --- | --- |
| `#bean:mySorter` | The bean with this name in the [registry](registry.md). `#mySorter` is the same. |
| `#class:com.foo.MySorter` | A new instance of this class. It can have arguments that are numbers, `true` or `false`, text in quotes, or `null`: `#class:com.foo.MySorter(10, 'Hello', true)` |
| `#type:com.foo.MySorter` | The one bean of this class or interface in the registry. When there is none, or more than one, the application does not start. |
| `#autowired` | The same, for the class or interface that the option needs |

**Java**

```java
from("file:data/inbox?sorter=#bean:mySorter")
    .to("log:orders");
```

**XML**

```xml
<route>
    <from uri="file:data/inbox?sorter=#bean:mySorter"/>
    <to uri="log:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:data/inbox
      parameters:
        sorter: "#bean:mySorter"
      steps:
        - to:
            uri: log:orders
```

> **Tip**
> In YAML, put a value that starts with `#` in quotes. Without them, it is a comment.

## Values from the configuration

Do not write addresses and passwords in the route. Use [property placeholders](using-propertyplaceholder.md):

 
| Value | What it is |
| --- | --- |
| `{{shop.host}}` | The property `shop.host`, such as from `application.properties` |
| `{{env:SHOP_HOST}}` | The environment variable `SHOP_HOST` |
| `{{shop.host:localhost}}` | The property, or `localhost` when it is not set |
| `{{?shop.timeout}}` | The property. When it is not set, the option is left out, and has its default value. |
| `#property:shop.password` | The property, for the whole value of one option. Camel uses the value as it is, so this is good for passwords. |

For passwords in a vault, see [Secrets and Vaults](vaults.md).

## Passwords and special characters

In a URI, some characters have a meaning. A `+` is a space, `&` starts the next option, and `%` starts a code such as `%20`. So the password `se+re?t&23` is not used as you typed it. To write `%2B` or `%26` does not help.

Put such a value in `RAW(...)`, and Camel uses it as it is:

**Java**

```java
from("file:data/inbox")
    .to("ftp:joe@ftp.example.com?password=RAW(se+re?t&23)");
```

**XML**

```xml
<route>
    <from uri="file:data/inbox"/>
    <to uri="ftp:joe@ftp.example.com?password=RAW(se+re?t&amp;23)"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:data/inbox
      steps:
        - to:
            uri: ftp:joe@ftp.example.com
            parameters:
              password: "se+re?t&23"  # RAW is not needed here
```

You need this most when the password comes from the configuration, as you do not see its characters:

**Java**

```java
from("file:data/inbox")
    .to("ftp:joe@ftp.example.com?password=RAW({{ftp.password}})");
```

**XML**

```xml
<route>
    <from uri="file:data/inbox"/>
    <to uri="ftp:joe@ftp.example.com?password=RAW({{ftp.password}})"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:data/inbox
      steps:
        - to:
            uri: ftp:joe@ftp.example.com
            parameters:
              password: "{{ftp.password}}"  # RAW is not needed here
```

For an environment variable, it is `RAW({{env:FTP_PASSWORD}})`.

 
| Where you write the value | Is `RAW` needed? |
| --- | --- |
| In a URI, in any language | Yes, for a value with `+`, `&` or `%` |
| Under `parameters` in YAML | Not for passwords and other secret options, and not for a value with an `&` that is written there. Yes, for another option with a `+`, or from a placeholder. See [the YAML DSL](../components/next/others/yaml-dsl.md#_values_with_an_in_parameters). |
| In the [Endpoint DSL](Endpoint-dsl.md) | No |
| With `#property:name` | No |

A value that has a `)` followed by an `&` ends too early. Use curly brackets for it: `RAW{se+re)t&23}`.

You may also see `RAW($simple{env:FTP_PASSWORD})` in older routes. This does not work in an address that depends on the message, such as with `toD` or `pollEnrich`. A property placeholder does.

## The & in XML

In XML, write `&amp;` for each `&` in a URI, and `&lt;` for `<`:

```xml
<from uri="file:data/inbox?delete=true&amp;delay=5000"/>
```

With only `&`, the file is not valid XML, and the error is:

```text
The reference to entity "delay" must end with the ';' delimiter.
```

A long URI can have several lines. Start the new line **after** the `&amp;`:

```xml
<from uri="file:data/inbox?delete=true&amp;
           delay=5000&amp;
           include=.*[.]csv"/>
```

When the `&amp;` is at the start of the next line, the spaces before it become a part of the value, and the option gets a wrong value, such as `true` with spaces after it.

## Many different endpoints

Camel creates an endpoint once, and uses it again for each message. The endpoints of the routes stay until the application stops. For addresses that depend on the message, such as with `toD`, Camel keeps the last 1000. To change this:

**Application Properties**

```properties
camel.main.globalOptions.CamelMaximumEndpointCacheSize = 500
```

**Java**

```java
// before the CamelContext starts
context.getGlobalOptions()
    .put(Exchange.MAXIMUM_ENDPOINT_CACHE_SIZE, "500");
```

`camel get endpoint` shows the endpoints of a running application, and how many messages went through each one.

## In Java

You seldom need the endpoint itself. To send or read a message from your own code, use a [ProducerTemplate](producertemplate.md) or a [ConsumerTemplate](consumertemplate.md).

```java
FileEndpoint inbox = context.getEndpoint("file:data/inbox", FileEndpoint.class);
```

An [`Endpoint`](https://www.javadoc.io/doc/org.apache.camel/camel-api/latest/org/apache/camel/Endpoint.html) creates the objects that do the work: a consumer (`createConsumer`), a producer (`createProducer`), or a consumer that reads when you ask it to (`createPollingConsumer`). See [CamelContext](camelcontext.md) for how these belong together. In the book of patterns, this is a [Message Endpoint](../components/next/eips/messaging-concepts.md#_message_endpoint).