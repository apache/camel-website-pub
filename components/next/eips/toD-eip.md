# To D

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

To D sends the message to an endpoint that depends on the message, such as a queue for each region. The _D_ stands for _dynamic_: Camel computes the URI for each message, and then does the same as [To](to-eip.md).

## Example

The URI is a [Simple](../languages/simple-language.md) expression. When the header `region` is `emea`, the order goes to the queue `orders-emea`:

**Java**

```java
from("direct:order")
    .toD("jms:queue:orders-${header.region}");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <toD uri="jms:queue:orders-${header.region}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - toD:
            uri: "jms:queue:orders-${header.region}"
```

 
| Use | When |
| --- | --- |
| [To](to-eip.md) | The endpoint is always the same. This is the normal case, and the fastest. |
| To D | The endpoint depends on the message, such as a queue for each region |
| [Recipient List](recipientList-eip.md) | The message goes to several endpoints, and the message says which ones |

## Keep Control of the URI

> **Warning**
> Never take the whole URI from the message, as in `toD("${header.target}")`, when somebody else can set the header, such as the client of a web service. That person could send the message to any component in your application, such as a file or a server of their choice.

Write as much of the URI as you can in the route, at least the component and the server. When the URI has to come from the message, say with `allowedSchemes` which components it can use. Camel rejects all others:

**Java**

```java
from("direct:start")
    .toD().allowedSchemes("http,https").uri("${header.target}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <toD uri="${header.target}" allowedSchemes="http,https"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - toD:
            uri: "${header.target}"
            allowedSchemes: "http,https"
```

This limits the components, but not the servers. [Wire Tap](wireTap-eip.md) has this option too.

## Values with Special Characters

A `` ` in a value becomes a space, and a `&` ends the value. This is so in every URI, but here you do not know the values. Put a value in `+RAW(...) ``, and it is used as it is:

**Java**

```java
from("direct:search")
    .toD("http:shop.acme.com/search?q=RAW(${header.query})");
```

**XML**

```xml
<route>
  <from uri="direct:search"/>
  <toD uri="http:shop.acme.com/search?q=RAW(${header.query})"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - toD:
            uri: http:shop.acme.com/search
            parameters:
              q: "RAW(${header.query})"
```

When the value can have a `)` in it, use `RAW{...}`. See [raw values](../../../manual/endpoint.md#_configuring_parameter_values_using_raw_values_such_as_passwords).

## Other Languages

For another [language](../languages/index.md) than Simple, start with `language:` and its name. Here, [XPath](../languages/xpath-language.md) reads the URI from the XML document of the message:

**Java**

```java
from("direct:start")
    .toD("language:xpath:/order/@uri");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <toD uri="language:xpath:/order/@uri"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - toD:
            uri: language:xpath:/order/@uri
```

To call the [Language](../language-component.md) component with `toD`, name the language of the URI first: `language:simple:language:groovy:resource:classpath:scripts/${header.type}.groovy`.

## Many Different URIs

Each different URI is an endpoint of its own, with its own producer and maybe its own connection. For a few regions this is fine. For a URI with an order number in it, it would be very slow. So the components that are used most only need one endpoint for all these URIs:

 
| Kind | Components with this optimization |
| --- | --- |
| HTTP | `camel-http`, `camel-jetty`, `camel-netty-http`, `camel-undertow`, `camel-vertx-http` |
| Messaging | `camel-activemq`, `camel-activemq6`, `camel-amqp`, `camel-aws2-sqs`, `camel-hivemq`, `camel-jms`, `camel-kafka`, `camel-paho`, `camel-paho-mqtt5`, `camel-sjms`, `camel-sjms2`, `camel-spring-rabbitmq` |
| Files | `camel-azure-files`, `camel-file`, `camel-ftp`, `camel-jsch`, `camel-mina-sftp`, `camel-smb` |
| Others | `camel-caffeine`, `camel-dynamic-router`, `camel-sql` |

Nothing needs to be configured. The name of the component must be written in the route, or come from a [property placeholder](../../../manual/using-propertyplaceholder.md), so Camel knows it when the route starts.

Camel does not optimize an HTTP component or `camel-dynamic-router` with a name of its own, as in [Two connections with the same component](../../../manual/component.md#_two_connections_with_the_same_component).

For these and all other components, the best way is a fixed endpoint with [To](to-eip.md), and the values in headers, when the component has headers for them. Otherwise, `toD` keeps the last 1000 producers. Set another number with `cacheSize`, or `-1` for no cache.

## What Is Different with One Endpoint

You can see the optimization in logs, in tests and in the headers. For HTTP, this route:

**Java**

```java
from("direct:login")
    .toD("http:myloginserver:8080/login?userid=${header.userName}");
```

**XML**

```xml
<route>
  <from uri="direct:login"/>
  <toD uri="http:myloginserver:8080/login?userid=${header.userName}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:login
      steps:
        - toD:
            uri: http:myloginserver:8080/login
            parameters:
              userid: "${header.userName}"
```

does the same as this one:

_Java-only: what Camel does_

```java
from("direct:login")
    .setHeader(Exchange.HTTP_PATH, constant("/login"))
    .setHeader(Exchange.HTTP_QUERY, simple("userid=${header.userName}"))
    .to("http:myloginserver:8080")
    .removeHeader(Exchange.HTTP_PATH)
    .removeHeader(Exchange.HTTP_QUERY);
```

 
| Component | What is different |
| --- | --- |
| HTTP | 
-   Do not set the headers `CamelHttpPath` and `CamelHttpQuery` yourself. `toD` uses them. To set them, use `to`.
    
-   The exchange property `CamelToEndpoint` has only the server, `myloginserver:8080`. To log the whole URL, set `logHttpActivity=true` on the [HTTP](../http-component.md) endpoint.
    
-   An encoded character in the path, such as `%2F`, is sent as it is. With `to`, or with `camel-undertow`, it can become a `/`.
    





 |
| Kafka, JMS and other messaging | 

-   The endpoint has the text of the expression as its name, such as `kafka:${header.topic}`. The real name is in a header, such as `CamelKafkaOverrideTopic` or `CamelJmsDestinationName`.
    
-   In tests, `mockEndpoints("kafka:orders")` does not find it. Use a pattern such as `kafka:*`, and check the header.
    





 |

To turn this off, set `allowOptimisedComponents` to `false`. To see if it is used, set the log level of `org.apache.camel.processor.SendDynamicProcessor` to `DEBUG`. When the route starts, Camel logs:

```text
Detected SendDynamicAware component: http optimising toD:
 http:myloginserver:8080/login?userid=${header.userName}
```

## Options

The To D eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **uri** | **Required** The uri of the endpoint to send to. The uri can be dynamic computed using the simple language. |  | String |
| **variableSend** | To use a variable as the source for the message body to send. This makes it handy to use variables for user data and to easily control what data to use for sending and receiving. The headers of the current message are still used. |  | String |
| **variableReceive** | To use a variable to store the received message body (only body, not headers). This makes it handy to use variables for user data and to easily control what data to use for sending and receiving. The received body is stored only in this variable, and not on the current message. |  | String |
| **pattern** | 
Sets the optional ExchangePattern used to invoke this endpoint.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **cacheSize** | Sets the maximum size used by the ProducerCache which is used to cache and reuse producers when uris are reused. Use 0 for default cache size, or -1 to turn cache off. |  | Integer |
| **ignoreInvalidEndpoint** | Whether to ignore invalid endpoint URIs and skip sending the message. | false | Boolean |
| **allowOptimisedComponents** | Whether to allow components to optimise toD if they are SendDynamicAware. | true | Boolean |
| **autoStartComponents** | Whether to auto startup components when toD is starting up. | true | Boolean |
| **allowedSchemes** | Sets an optional comma-separated allow-list of component schemes that the dynamic recipient may resolve to (e.g. http,https). When set, a dynamic endpoint whose scheme is not in the list is rejected. This is a defence-in-depth restriction, useful for low-code / Kamelet deployments; by default (unset) any scheme is allowed. |  | String |

## Message Body

The message body at each side of the To D EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP input** | what the producer of its endpoint sends | 
With variableSend the variable is sent, and the body is not read.

-   With `variableSend` set: `any`
    





 |
| **EIP output** | what the producer of its endpoint leaves | 

What the producer of the endpoint leaves. With variableReceive the reply goes into the variable, and the body stays as it was.

-   With `variableReceive` set: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The To D eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelToEndpoint** | Endpoint URI where this Exchange is being sent to. |  | String |