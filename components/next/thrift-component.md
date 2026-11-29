# Thrift

**Since Camel 2.20**

**Both producer and consumer are supported**

The Thrift component allows you to call or expose Remote Procedure Call (RPC) services using [Apache Thrift](https://thrift.apache.org/) binary communication protocol and serialization mechanism.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-thrift</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

thrift://service\[?options\]

## Configuring Options

Camel components are configured on two separate levels:

-   component level
    
-   endpoint level
    

### Configuring Component Options

At the component level, you set general and shared configurations that are, then, inherited by the endpoints. It is the highest configuration level.

For example, a component may have security settings, credentials for authentication, urls for network connection and so forth.

Some components only have a few options, and others may have many. Because components typically have pre-configured defaults that are commonly used, then you may often only need to configure a few options on a component; or none at all.

You can configure components using:

-   the [Component DSL](../../manual/component-dsl.md).
    
-   in a configuration file (`application.properties`, `*.yaml` files, etc).
    
-   directly in the Java code.
    

### Configuring Endpoint Options

You usually spend more time setting up endpoints because they have many options. These options help you customize what you want the endpoint to do. The options are also categorized into whether the endpoint is used as a consumer (_from_), as a producer (_to_), or both.

Configuring endpoints is most often done directly in the endpoint URI as _path_ and _query_ parameters. You can also use the [Endpoint DSL](../../manual/Endpoint-dsl.md) and [DataFormat DSL](../../manual/dataformat-dsl.md) as a _type safe_ way of configuring endpoints and data formats in Java.

A good practice when configuring options is to use [Property Placeholders](../../manual/using-propertyplaceholder.md).

Property placeholders provide a few benefits:

-   They help prevent using hardcoded urls, port numbers, sensitive information, and other settings.
    
-   They allow externalizing the configuration from the code.
    
-   They help the code to become more flexible and reusable.
    

The following two sections list all the options, firstly for the component followed by the endpoint.

## Component Options

The Thrift component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which mean any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **useGlobalSslContextParameters** (security) | Determine if the thrift component is using global SSL context parameters. | false | boolean |

## Endpoint Options

The Thrift endpoint is configured using URI syntax:

thrift:host:port/service

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (common) | **Required** The Thrift server host name. This is localhost or 0.0.0.0 (if not defined) when being a consumer or remote server host name when using producer. |  | String |
| **port** (common) | **Required** The Thrift server port. |  | int |
| **service** (common) | **Required** Fully qualified service name from the thrift descriptor file (package dot service definition name). |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clientTimeout** (common) | Socket timeout (SO\_TIMEOUT) in milliseconds. On a consumer it applies to the connections accepted from clients. On a producer it is only used when negotiationType is SSL. |  | int |
| **compressionType** (common) | 
Protocol compression mechanism type.

Enum values:

-   NONE
    
-   ZLIB
    





 | NONE | ThriftCompressionType |
| **exchangeProtocol** (common) | 

Exchange protocol serialization type.

Enum values:

-   BINARY
    
-   JSON
    
-   SJSON
    
-   COMPACT
    





 | BINARY | ThriftExchangeProtocol |
| **maxPoolSize** (consumer) | The Thrift server consumer max thread pool size. | 10 | int |
| **muteException** (consumer) | If enabled and an Exchange failed processing on the consumer side, the Thrift client receives a generic error that does not contain the exception’s message. An exception that the Thrift method declares in the IDL is still sent as it is. | true | boolean |
| **poolSize** (consumer) | The Thrift server consumer initial thread pool size. | 1 | int |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which mean any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **method** (producer) | The Thrift invoked method name. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **synchronous** (advanced) | Sets whether synchronous processing should be strictly used. | false | boolean |
| **negotiationType** (security) | 

Security negotiation type.

Enum values:

-   PLAINTEXT
    
-   SSL
    
-   SASL
    





 | PLAINTEXT | ThriftNegotiationType |
| **sslParameters** (security) | Configuration parameters for SSL/TLS security negotiation. |  | SSLContextParameters |

## Message Headers

The Thrift component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelThriftMethodName** (consumer) Constant: [`THRIFT_METHOD_NAME_HEADER`](https://javadoc.io/doc/org.apache.camel/camel-thrift/latest/org/apache/camel/component/thrift/ThriftConstants.html#THRIFT_METHOD_NAME_HEADER) | Method name handled by the consumer service. |  | String |

## Message Body

The message body at each side of the Thrift component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `list` or `null` | 
A List of the arguments of the called method, in the order of the IDL, with the method name in the CamelThriftMethodName header. A method without arguments gives no body, or an empty List with synchronous=true.

-   With `synchronous=true`: `list`
    





 |
| **Consumer reply** | `any` | The result of the method: the body is converted to its return type, so text works for an i32, and a struct result needs the Thrift struct. Ignored for a void method. No body, or a body that does not convert, gives the client an error. |
| **Producer input** | `list`, `pojo`, `text` or `null` | A List of the arguments of the method, in the order of the IDL; a body that is not a List is the one argument, no body calls a method without arguments. A binary argument is a ByteBuffer, not a byte array; a method whose one argument is a list needs it wrapped in a List. |
| **Producer output** | `unknown` | The result of the method, of its return type in the IDL: a number, a boolean, a String, a ByteBuffer, a Thrift struct, or a List, Set or Map; no body for a void or oneway method. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Thrift method parameters mapping

Parameters in the called procedure must be passed as a list of objects inside the message body. The primitives are converted from the objects on the fly. To correctly find the corresponding method, all types must be transmitted regardless of the values. Please see an example below, how to pass different parameters to the method with the Camel body:

_Java-only: passing different parameter types in the Thrift method request body_

```java
List requestBody = new ArrayList();

requestBody.add((boolean)true);
requestBody.add((byte)THRIFT_TEST_NUM1);
requestBody.add((short)THRIFT_TEST_NUM1);
requestBody.add((int)THRIFT_TEST_NUM1);
requestBody.add((long)THRIFT_TEST_NUM1);
requestBody.add((double)THRIFT_TEST_NUM1);
requestBody.add("empty"); // String parameter
requestBody.add(ByteBuffer.allocate(10)); // binary parameter
requestBody.add(new Work(THRIFT_TEST_NUM1, THRIFT_TEST_NUM2, Operation.MULTIPLY)); // Struct parameter
requestBody.add(new ArrayList<Integer>()); // list parameter
requestBody.add(new HashSet<String>()); // set parameter
requestBody.add(new HashMap<String, Long>()); // map parameter

Object responseBody = template.requestBody("direct:thrift-alltypes", requestBody);
```

A method with one argument can also take that argument as the body itself, without a list, and it is mapped the same way: an `Integer` body calls a method with one `i32` argument. A method whose one argument is a list still needs it wrapped in a list.

Incoming parameters in the service consumer will also be passed to the message body as a list of objects.

The body at the end of the consumer route is the result of the method, converted to its return type. For a method with a return type, no body, or a body that does not convert to that type, fails the call: the client gets a `TApplicationException` instead of a null result, or `0` for a numeric result. The body is ignored for a `void` method.

## Examples

Below is a simple synchronous method invoke with host and port parameters

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:thrift-calculate")
    .to("thrift://localhost:1101/org.apache.camel.component.thrift.generated.Calculator?method=calculate&synchronous=true");
```

```xml
<route>
  <from uri="direct:thrift-calculate"/>
  <to uri="thrift://localhost:1101/org.apache.camel.component.thrift.generated.Calculator?method=calculate&amp;synchronous=true"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:thrift-calculate
      steps:
        - to:
            uri: thrift://localhost:1101/org.apache.camel.component.thrift.generated.Calculator
            parameters:
              method: calculate
              synchronous: true
```

Thrift service consumer with asynchronous communication

-   Java
    
-   XML
    
-   YAML
    

```java
from("thrift://localhost:1101/org.apache.camel.component.thrift.generated.Calculator")
    .to("direct:thrift-service");
```

```xml
<route>
  <from uri="thrift://localhost:1101/org.apache.camel.component.thrift.generated.Calculator"/>
  <to uri="direct:thrift-service"/>
</route>
```

```yaml
- route:
    from:
      uri: thrift://localhost:1101/org.apache.camel.component.thrift.generated.Calculator
      steps:
        - to:
            uri: direct:thrift-service
```

It’s possible to automate Java code generation for .thrift files using **thrift-maven-plugin**, but before start the thrift compiler binary distribution for your operating system must be present on the running host.

## SSL/TLS

Set `negotiationType=SSL` and configure `sslParameters` to use SSL/TLS. SSL/TLS requires the synchronous communication mode (`synchronous=true`), on the producer and on the consumer: an endpoint that combines `negotiationType=SSL` with `synchronous=false` (the default) fails to start. The `SASL` negotiation type is not supported, and an endpoint configured with it fails to start.

The consumer creates its server socket from the SSL context of `sslParameters`, so all of its settings apply: the key managers (required, with the `keyPassword` of a key protected by a password), the trust managers, the secure socket protocols and cipher suites, and the server parameters. For example, require a client certificate with `serverParameters.clientAuthentication=REQUIRE` and trust managers that trust the certificates of the clients:

```java
KeyStoreParameters keyStore = new KeyStoreParameters();
keyStore.setResource("file:server-keystore.jks");
keyStore.setPassword("changeit");
KeyManagersParameters keyManagers = new KeyManagersParameters();
keyManagers.setKeyStore(keyStore);
keyManagers.setKeyPassword("changeit");

KeyStoreParameters trustStore = new KeyStoreParameters();
trustStore.setResource("file:client-truststore.jks");
trustStore.setPassword("changeit");
TrustManagersParameters trustManagers = new TrustManagersParameters();
trustManagers.setKeyStore(trustStore);

SSLContextServerParameters serverParameters = new SSLContextServerParameters();
serverParameters.setClientAuthentication("REQUIRE");

SSLContextParameters sslParameters = new SSLContextParameters();
sslParameters.setKeyManagers(keyManagers);
sslParameters.setTrustManagers(trustManagers);
sslParameters.setServerParameters(serverParameters);
context.getRegistry().bind("sslParams", sslParameters);

from("thrift://0.0.0.0:1101/org.apache.camel.component.thrift.generated.Calculator?negotiationType=SSL&sslParameters=#sslParams&synchronous=true")
    .to("direct:thrift-service");
```

The producer builds its TLS connection from the full SSL context of `sslParameters`, the same as the consumer. All SSL settings apply: the key managers (client certificate for mTLS), trust managers, protocols, cipher suites, named groups, signature schemes and the post-quantum preference. Without trust managers, the JVM default trust store is used. The producer verifies that the server certificate matches the host name of the URI.

For mTLS (the producer sends a client certificate), configure the key managers of `sslParameters` with the client certificate and key, and the trust managers with the CA that signed the server certificate, and add `synchronous=true`:

```java
KeyManagersParameters keyManagers = new KeyManagersParameters();
keyManagers.setKeyStore(keyStore);
keyManagers.setKeyPassword("keyPassword");

TrustManagersParameters trustManagers = new TrustManagersParameters();
trustManagers.setKeyStore(trustStore);

SSLContextParameters sslParameters = new SSLContextParameters();
sslParameters.setKeyManagers(keyManagers);
sslParameters.setTrustManagers(trustManagers);
context.getRegistry().bind("sslParams", sslParameters);

to("thrift://server:9090/org.example.Calculator?negotiationType=SSL&sslParameters=#sslParams&synchronous=true");
```

## Errors sent to the client

When the exchange of a consumer fails, the Thrift client receives an error. An exception that the Thrift method declares in the IDL (such as `throws (1:InvalidOperation ouch)`) belongs to the service contract and is sent as it is. Any other exception is sent as a generic `TApplicationException` of type `INTERNAL_ERROR`, without the message of the exception, as long as the `muteException` option is enabled (the default). Set `muteException=false` to send the message of the exception to the client.

## For more information, see these resources

[Thrift project GitHub](https://github.com/apache/thrift/) [https://thrift.apache.org/tutorial/java](https://thrift.apache.org/tutorial/java) \[Apache Thrift Java tutorial\]