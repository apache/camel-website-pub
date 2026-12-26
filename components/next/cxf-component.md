# CXF

**Since Camel 1.0**

**Both producer and consumer are supported**

The CXF component provides integration with [Apache CXF](http://cxf.apache.org) for connecting to [JAX-WS](http://cxf.apache.org/docs/jax-ws.md) services hosted in CXF.

> **Tip**
> When using CXF in streaming mode - check the DataFormat options below, then also read about [stream caching](../../manual/stream-caching.md).

Maven users must add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-cxf-soap</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

There are two URI formats for this endpoint: **cxfEndpoint** and **someAddress**.

cxf:bean:cxfEndpoint\[?options\]

Where **cxfEndpoint** represents a bean ID that references a bean in the Spring bean registry. With this URI format, most of the endpoint details are specified in the bean definition.

cxf://someAddress\[?options\]

Where `someAddress` specifies the CXF endpoint’s address. With this URI format, most of the endpoint details are specified using options.

A producer can leave out the address when it has a `wsdlURL`: it then sends the requests to the address that the WSDL gives for the port (the `location` of its `soap:address`). Set `serviceName` and `portName` when the WSDL has more than one service or port:

cxf://?wsdlURL=classpath:wsdl/orders.wsdl&serviceName={http://example.com/orders}OrderService&portName={http://example.com/orders}OrderPort&dataFormat=PAYLOAD

The producer reads the WSDL of `wsdlURL` when the route starts, as it creates the CXF client then. So a remote WSDL that cannot be read stops the route, and the CamelContext, from starting. Keep a copy of the WSDL on the classpath (`wsdlURL=classpath:…​`), or set `lazyStartProducer=true` to create the client, and read the WSDL, with the first message. That message then fails when the WSDL cannot be read, and the next message tries again.

For either style above, you can append options to the URI as follows:

cxf:bean:cxfEndpoint?wsdlURL=wsdl/hello\_world.wsdl&dataFormat=PAYLOAD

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

The CXF component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **allowStreaming** (advanced) | Whether to allow CXF to keep the last message part of an incoming SOAP message as a javax.xml.transform.Source read from the stream, instead of parsing it into a DOM. Only used when dataFormat is PAYLOAD. The component sets the value on each endpoint that it creates, including a bean: endpoint, unless the endpoint URI sets allowStreaming. If not set, an endpoint that has no allowStreaming value uses the JVM system property org.apache.camel.component.cxf.streaming, and allows streaming when that property is not set either. |  | Boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **synchronous** (advanced) | Whether to always process the exchange synchronously. If true, the producer invokes the CXF Client without a callback and waits until the invocation returns, and the consumer runs the route without a CXF continuation. The component sets the value on each endpoint that it creates, including a bean: endpoint, unless the endpoint URI sets synchronous. | false | boolean |
| **headerFilterStrategy** (filter) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |
| **useGlobalSslContextParameters** (security) | Whether to use the global SSL context parameters of the CamelContext for each endpoint that the component creates and that has no sslContextParameters. The producer uses them for the HTTPS requests that it sends. The consumer does not use them. | false | boolean |

## Endpoint Options

The CXF endpoint is configured using URI syntax:

cxf:beanId:address

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **beanId** (common) | The id of a CxfEndpoint bean in the registry to use as this endpoint. Written in the path of the endpoint URI in place of the service address, with the prefix bean:, for example bean:orderEndpoint. The component sets the options of the endpoint URI on that bean, so endpoint URIs with different options must not share one bean instance. |  | String |
| **address** (service) | The service address, for example [http://localhost:9000/orders](http://localhost:9000/orders). The consumer receives requests at this address, and the producer sends requests to it. A producer with no address sends requests to the address that the WSDL (see wsdlURL) gives for the port. The CamelDestinationOverrideUrl header replaces this address for a request that the producer sends over HTTP. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **dataFormat** (common) | 
How the SOAP message is represented in the Camel message body. POJO: the parameters of the operation as Java objects (requires serviceClass). PAYLOAD: the contents of the soap:Body as a CxfPayload. RAW: the raw message stream from the transport layer, with most CXF interceptors removed, so SOAP headers are not available. CXF\_MESSAGE: a SAAJ SOAPMessage, processed by the full set of CXF interceptors. MESSAGE is deprecated and is the same as RAW.

Enum values:

-   PAYLOAD
    
-   RAW
    
-   MESSAGE
    
-   CXF\_MESSAGE
    
-   POJO
    





 | POJO | DataFormat |
| **wrappedStyle** (common) | Whether to use the document-literal wrapped style instead of the document-literal bare style for the operations of serviceClass. Not used for RPC-style operations or when serviceClass is a Provider. Otherwise, if not set, CXF uses the parameterStyle of the SOAPBinding annotation, and the wrapped style when there is none. The consumer does not use it when dataFormat is CXF\_MESSAGE. |  | Boolean |
| **muteException** (consumer) | Whether to hide the exception of a failed exchange from the client. If true, the fault that the consumer returns does not contain the class or the message of the exception. This does not apply to a CXF Fault or an exception with the WebFault annotation, nor to a Camel message body that is a Throwable or a CxfPayload with a soap:Fault. | true | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **cookieHandler** (producer) | To use a custom org.apache.camel.http.base.cookie.CookieHandler to keep the cookies of an HTTP session between the requests that the producer sends. An InstanceCookieHandler keeps the cookies in the handler itself, and an ExchangeCookieHandler keeps them in an exchange property. The consumer does not use it. |  | CookieHandler |
| **defaultOperationName** (producer) | The name of the operation that the producer invokes. Used when the Camel message has no CamelCxfOperationName header. If neither the CamelCxfOperationName header nor this option is set, the producer invokes the first operation that CXF returns for the service, in an order that is not defined. If neither wsdlURL nor serviceClass is set, the producer sets this option to Invoke. |  | String |
| **defaultOperationNamespace** (producer) | The namespace of the operation named by the CamelCxfOperationName header or by defaultOperationName. Used when the Camel message has no CamelCxfOperationNamespace header. If neither the CamelCxfOperationNamespace header nor this option is set, the producer uses the namespace of the service, which is the namespace of serviceName when serviceName is set. If neither wsdlURL nor serviceClass is set, the producer sets this option to [http://camel.apache.org/cxf/jaxws/dispatch](http://camel.apache.org/cxf/jaxws/dispatch). |  | String |
| **hostnameVerifier** (producer) | To use a custom javax.net.ssl.HostnameVerifier for the HTTPS requests that the producer sends. Not used for reading the WSDL that wsdlURL points to. The consumer does not use it. |  | HostnameVerifier |
| **sslContextParameters** (producer) | To use a custom org.apache.camel.support.jsse.SSLContextParameters for the HTTPS requests that the producer sends. If not set, the component sets it to the global SSL context parameters when it creates the endpoint and its own useGlobalSslContextParameters option is true. Not used for reading the WSDL that wsdlURL points to. The consumer does not use it. |  | SSLContextParameters |
| **wrapped** (producer) | Whether to invoke a document-literal wrapped operation in its wrapped form instead of its unwrapped form. If true and dataFormat is POJO, the Camel message body of the request must hold the wrapper object in place of the parameters of the operation. Only the request is in wrapped form: the reply body is a MessageContentsList with the return value of the operation, as when this option is false, not the response wrapper object. The consumer does not use it. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **allowStreaming** (advanced) | Whether to allow CXF to keep the last message part of an incoming SOAP message as a javax.xml.transform.Source read from the stream, instead of parsing it into a DOM. Only used when dataFormat is PAYLOAD. The component sets it to the value of its own allowStreaming option when it creates the endpoint, including a bean: endpoint, unless the endpoint URI sets it. If not set, the endpoint uses the JVM system property org.apache.camel.component.cxf.streaming, and allows streaming when that property is not set either. |  | Boolean |
| **bus** (advanced) | To use a custom configured CXF Bus. |  | Bus |
| **continuationTimeout** (advanced) | The timeout in milliseconds of the CXF continuation that the consumer uses to process the exchange asynchronously. If it expires before the route has completed, the consumer returns a fault to the client and sets an ExchangeTimedOutException on the exchange. Use 0 for no timeout. Not used when synchronous is true or when the consumer gets no continuation from the transport, for example with the JMS transport. | 30000 | long |
| **cxfBinding** (advanced) | To use a custom CxfBinding to control the binding between Camel Message and CXF Message. |  | CxfBinding |
| **cxfConfigurer** (advanced) | To use a custom org.apache.camel.component.cxf.jaxws.CxfConfigurer to configure CXF in Java code. Its configure method receives the CXF factory bean before the client or server is created, and configureClient and configureServer receive the created Client or Server. |  | CxfConfigurer |
| **defaultBus** (advanced) | Whether to set the Bus of this endpoint as the CXF default bus by calling BusFactory.setDefaultBus. This applies to a Bus set with the bus option as well as to a Bus that the endpoint creates. | false | boolean |
| **headerFilterStrategy** (advanced) | To use a custom HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |
| **mergeProtocolHeaders** (advanced) | Whether to copy a protocol header to the Camel message as one String instead of a List when it has more than one value. The values are joined by a comma and a space. This applies to the request that the consumer receives and to the response that the producer receives. Sets the exchange property CamelCxfProtocolHeadersMerged to true. | false | boolean |
| **mtomEnabled** (advanced) | Whether to send SOAP messages with MTOM, so that CXF writes them as XOP packages. Sets the exchange property mtom-enabled to the value of this option. The producer copies the property to the CXF request message, and the consumer copies it to the CXF response message. When dataFormat is RAW, CXF does not write the Camel message body as an XOP package. | false | boolean |
| **properties** (advanced) | To set additional CXF options using the key/value pairs from the Map. For example to turn on stacktraces in SOAP faults, properties.faultStackTraceEnabled=true. This is a multi-value option with prefix: properties. |  | Map |
| **schemaValidationEnabled** (advanced) | Whether to validate the incoming and outgoing SOAP messages of the endpoint against the XML schema of the service. Sets the CXF property schema-validation-enabled to the value of this option. If not set, CXF validates only when another setting enables validation, for example the SchemaValidation annotation on serviceClass. When dataFormat is RAW, CXF does not validate the messages. | false | Boolean |
| **skipPayloadMessagePartCheck** (advanced) | Whether to skip the check that each element in the SOAP body matches the message part that the operation declares. Sets the CXF property soap.no.validate.parts to true. This is not XML schema validation, which schemaValidationEnabled controls. If dataFormat is PAYLOAD and neither wsdlURL nor serviceClass is set, the producer sets this option to true. | false | boolean |
| **synchronous** (advanced) | Whether to always process the exchange synchronously. If true, the producer invokes the CXF Client without a callback and waits until the invocation returns, and the consumer runs the route without a CXF continuation. The component sets it to the value of its own synchronous option when it creates the endpoint, including a bean: endpoint, unless the endpoint URI sets it. | false | boolean |
| **loggingFeatureEnabled** (logging) | Whether to add a LoggingFeature, which writes the incoming and outgoing SOAP messages of the endpoint to the log. The LoggingFeature writes them with SLF4J at INFO level to loggers whose names start with org.apache.cxf.services. | false | boolean |
| **loggingSizeLimit** (logging) | The size limit at which CXF truncates a SOAP message in the log. Sets the limit of the LoggingFeature that the endpoint adds when loggingFeatureEnabled is true. Use -1 for no limit. | 49152 | int |
| **skipFaultLogging** (logging) | Whether to skip the log entry that the PhaseInterceptorChain writes when an interceptor throws an exception, for example the exception of a failed exchange of the consumer. Sets the CXF property org.apache.cxf.logging.FaultListener to a FaultListener that skips this log entry. | false | boolean |
| **password** (security) | The password for HTTP Basic authentication. The producer puts it, together with the user name, in the protocol header Authorization of its HTTP requests. Only used when the username option is set. Not used for reading the WSDL that wsdlURL points to. The consumer does not use it. |  | String |
| **username** (security) | The user name for HTTP Basic authentication. The producer puts it, together with the password, in the protocol header Authorization of its HTTP requests. Only used when the password option is set. Not used for reading the WSDL that wsdlURL points to. The consumer does not use it. |  | String |
| **wsSecurityCallbackHandler** (security) | To use a custom javax.security.auth.callback.CallbackHandler for the WS-Security UsernameToken. CXF calls it with an org.apache.wss4j.common.ext.WSPasswordCallback that names the user, and the handler sets the password of that user. The producer uses it instead of wsSecurityPassword. The consumer uses it to look up the password of any user, for example from a vault, instead of wsSecurityUsername, wsSecurityPassword and wsSecurityCredentials. |  | CallbackHandler |
| **wsSecurityCredentials** (security) | A map of user name to password with the users that the consumer accepts in a WS-Security UsernameToken, as a reference to a java.util.Map bean, for example #bean:users. Used instead of wsSecurityUsername and wsSecurityPassword to accept more than one user without Java code. Not used when wsSecurityCallbackHandler is set. The producer does not use it. |  | Map |
| **wsSecurityPassword** (security) | The password of a WS-Security UsernameToken. The producer sends it in the UsernameToken, and the consumer requires it for the user of the wsSecurityUsername option. |  | String |
| **wsSecurityPasswordType** (security) | 

The type of the password in a WS-Security UsernameToken: Text for PasswordText, or Digest for PasswordDigest. The producer sends this type, and the consumer requires it. Not used when the WSDL of the service has a WS-SecurityPolicy, which then decides the type. Digest is no replacement for HTTPS: it uses SHA-1, and the consumer needs the plain password.

Enum values:

-   Text
    
-   Digest
    





 | Text | String |
| **wsSecurityUsername** (security) | The user name of a WS-Security UsernameToken. The producer sends a UsernameToken with this user name in the SOAP header of its requests. The consumer accepts only this user, with the password of the wsSecurityPassword option, unless wsSecurityCallbackHandler or wsSecurityCredentials is set. Needs the org.apache.cxf:cxf-rt-ws-security dependency. Send a UsernameToken with a plain text password over HTTPS only. |  | String |
| **bindingId** (service) | The id of the CXF binding, which is a namespace URI, for example [http://cxf.apache.org/bindings/xformat](http://cxf.apache.org/bindings/xformat) for the XML binding without a SOAP envelope. If not set, CXF uses the binding of the wsdl:port. The id [http://schemas.xmlsoap.org/wsdl/soap12/](http://schemas.xmlsoap.org/wsdl/soap12/) selects SOAP 1.2 when there is no WSDL. |  | String |
| **portName** (service) | The WSDL port, which is the name attribute of the wsdl:port element. Written as a QName in the form {namespaceURI}localPart, for example \\{http://example.org/orders}OrderPort. |  | String |
| **publishedEndpointUrl** (service) | The address to publish in the WSDL that the consumer serves at the service address followed by ?wsdl. It replaces the location of the address element in the wsdl:port. Use it when clients reach the service through another address, for example when the service is behind a proxy. |  | String |
| **serviceClass** (service) | The Java class of the service, for example a service endpoint interface or a class that implements one. Written as a fully qualified class name, for example org.example.orders.OrderService. Required when dataFormat is POJO, which is the default. Without a WSDL, CXF builds the service from this class. |  | Class |
| **serviceName** (service) | The WSDL service, which is the name attribute of the wsdl:service element. Written as a QName in the form {namespaceURI}localPart, for example \\{http://example.org/orders}OrderService. If not set and wsdlURL points to a WSDL with one service, that service is used. |  | String |
| **wsdlURL** (service) | The location of the WSDL. Can be on the classpath, file system, or be hosted remotely. |  | String |

## Message Headers

The CXF component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelCxfOperationName** (common) Constant: [`OPERATION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#OPERATION_NAME) | The name of the operation. |  | String |
| **CamelCxfOperationNamespace** (common) Constant: [`OPERATION_NAMESPACE`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#OPERATION_NAMESPACE) | The namespace of the operation named by the CamelCxfOperationName header or by defaultOperationName. The producer uses it in place of defaultOperationNamespace to find the operation to invoke. The consumer sets it to the namespace of the operation of the request. It is not set when dataFormat is RAW. |  | String |
| **CamelDestinationOverrideUrl** (common) Constant: [`DESTINATION_OVERRIDE_URL`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#DESTINATION_OVERRIDE_URL) | The address that the producer sends the request to, in place of the service address. With the cxf component, the HTTP transport of CXF uses it, and the Camel transport does not. |  | String |
| **ResponseContext** (common) Constant: [`RESPONSE_CONTEXT`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#RESPONSE_CONTEXT) | The CXF response context, as a Map. The producer sets it on the Camel message of the response. It holds the CXF properties of the CXF response message, for example the response code. The consumer copies its entries to the CXF response message, but exchange properties and values from the Camel message headers replace entries with the same key. The entry org.apache.cxf.message.Message.PROTOCOL\_HEADERS is not used, because the consumer builds the protocol headers from the Camel message headers. |  | Map |
| **CamelAuthentication** (common) Constant: [`AUTHENTICATION`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#AUTHENTICATION) | The authenticated user of the request, as a Subject. The consumer sets it from the SecurityContext of the CXF request message: the Subject of a LoginSecurityContext, or else a new Subject with the user Principal. |  | Subject |
| **RequestContext** (common) Constant: [`REQUEST_CONTEXT`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#REQUEST_CONTEXT) | The entries to add to the CXF request context, as a Map. The producer copies them to the CXF request context, but exchange properties and values from the Camel message headers replace entries with the same key. The entry org.apache.cxf.message.Message.PROTOCOL\_HEADERS is not used, because the producer builds the protocol headers from the Camel message headers. |  | Object |
| **CamelHttpUri** (consumer) Constant: [`HTTP_URI`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#HTTP_URI) | The URI of the request, for example /services/customers: the path without the scheme, host and query. The consumer sets it when the CXF transport gives the request URI, as the HTTP transport does. |  | String |
| **CamelHttpCharacterEncoding** (consumer) Constant: [`HTTP_CHARACTER_ENCODING`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#HTTP_CHARACTER_ENCODING) | The character encoding of the request body, which CXF takes from the charset of the Content-Type. The consumer sets it when the CXF message has an encoding. |  | String |
| **CamelCxfMessage** (common) Constant: [`SOAP_CXF_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#SOAP_CXF_MESSAGE) | The CXF message, as an org.apache.cxf.message.Message: the request message on the consumer, and the response message on the producer. It gives access to the CXF properties of the message, for example the HTTP.REQUEST servlet request on the consumer. |  | Message |
| **SOAPAction** (common) Constant: [`SOAP_ACTION`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#SOAP_ACTION) | The SOAPAction of the message, without the surrounding quotes. The consumer sets it from the SOAPAction of the request. The producer sends it, quoted, as the SOAPAction HTTP header of its request, and when neither the CamelCxfOperationName nor the CamelCxfOperationNamespace header is set, it also passes it to CXF in the request context. The name is not case-sensitive. |  | String |
| **org.apache.cxf.headers.Header.list** (common) Constant: [`SOAP_HEADER_LIST`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#SOAP_HEADER_LIST) | The SOAP headers of the message, as a List of org.apache.cxf.headers.Header (such as org.apache.cxf.binding.soap.SoapHeader). The consumer sets it to the SOAP headers of the request, and the producer to the SOAP headers of the response. The producer sends the SOAP headers of this List with its request, and the consumer with the reply. The header filter strategy (by default CxfHeaderFilterStrategy) selects which SOAP headers are kept. |  | List |
| **org.apache.cxf.message.Message.PROTOCOL\_HEADERS** (common) Constant: [`SOAP_PROTOCOL_HEADERS`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#SOAP_PROTOCOL_HEADERS) | The HTTP headers to send, as a Map from the header name to a List of values. The producer adds them to the HTTP headers of its request, and the consumer to the HTTP headers of the reply. The other message headers that the header filter strategy keeps are sent as HTTP headers as well, and replace an entry of this Map with the same name. |  | Map |
| **CamelHttpMethod** (consumer) Constant: [`SOAP_HTTP_METHOD`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#SOAP_HTTP_METHOD) | The HTTP method of the request, for example POST. The consumer sets it when the CXF transport gives the method, as the HTTP transport does. |  | String |
| **CamelHttpPath** (consumer) Constant: [`SOAP_HTTP_PATH`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#SOAP_HTTP_PATH) | The path of the request below the service address. The consumer sets it when the CXF transport gives the path, as the HTTP transport does. |  | String |
| **CamelHttpQuery** (consumer) Constant: [`SOAP_HTTP_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#SOAP_HTTP_QUERY) | The query string of the request, without the question mark, for example wsdl. The consumer sets it when the request has a query string. |  | String |
| **Content-Type** (common) Constant: [`SOAP_CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#SOAP_CONTENT_TYPE) | The Content-Type of the message, with its charset. The consumer sets it to the Content-Type of the request, and the producer to the Content-Type of the response. With dataFormat RAW, the producer sends it as the Content-Type of its request, and the consumer as the Content-Type of the reply. |  | String |
| **CamelHttpResponseCode** (common) Constant: [`SOAP_HTTP_RESPONSE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-cxf-soap/latest/org/apache/camel/component/cxf/common/message/CxfConstants.html#SOAP_HTTP_RESPONSE_CODE) | The HTTP status code of the response. The producer sets it to the status code of the response. On the consumer, the route sets it to choose the status code of the reply. |  | Integer |

## Message Body

The message body at each side of the CXF component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `list` or `null` | 
POJO: a MessageContentsList of the parameters of the operation, typed as the service class declares them, with its name in the CamelCxfOperationName header; null for an operation without parameters. PAYLOAD: a CxfPayload of the elements of the soap:Body and the SOAP headers. RAW: the stream of the whole SOAP envelope, without the operation name. CXF\_MESSAGE: the SAAJ SOAPMessage.

-   With `dataFormat=PAYLOAD`: `pojo` (`org.apache.camel.component.cxf.common.CxfPayload`)
    
-   With `dataFormat=RAW`: `stream`
    
-   With `dataFormat=MESSAGE`: `stream`
    
-   With `dataFormat=CXF_MESSAGE`: `pojo` (`jakarta.xml.soap.SOAPMessage`)
    





 |
| **Consumer reply** | `text`, `value`, `pojo`, `list` or `null` | 

POJO: the return value of the operation, of the type the service class declares (a byte array is one value), or a List or an Object array of it and the out and holder parameters; another type is a SOAP fault, so the request MessageContentsList only fits an echo. PAYLOAD: a CxfPayload, or the XML of the soap:Body contents as text, bytes, a stream or a DOM. RAW: the whole SOAP envelope as text, bytes, a stream or a file. CXF\_MESSAGE: a SOAPMessage, a javax.xml.transform Source, or the whole SOAP envelope as text, bytes, a stream or a DOM. A body that does not convert is a SOAP fault.

-   With `dataFormat=PAYLOAD`: `pojo`, `text`, `bytes`, `stream` or `null`
    
-   With `dataFormat=RAW`: `text`, `bytes`, `stream`, `file` or `null`
    
-   With `dataFormat=MESSAGE`: `text`, `bytes`, `stream`, `file` or `null`
    
-   With `dataFormat=CXF_MESSAGE`: `pojo`, `text`, `bytes` or `stream`
    





 |
| **Producer input** | `list`, `text`, `value`, `pojo` or `null` | 

POJO: the parameters of the operation (the CamelCxfOperationName header or defaultOperationName) as a List (or another Collection) or an Object array, or the one parameter as the body; each of the type the service class declares. Any other body, such as text or a byte array, is the one parameter. PAYLOAD: a CxfPayload, or the XML of the soap:Body contents as text, bytes, a stream, a file or a DOM. RAW: the whole SOAP envelope. CXF\_MESSAGE: a SOAPMessage, a javax.xml.transform Source, or the whole SOAP envelope as text, bytes, a stream or a DOM; another body fails.

-   With `dataFormat=PAYLOAD`: `pojo`, `text`, `bytes`, `stream` or `file`
    
-   With `dataFormat=RAW`: `text`, `bytes`, `stream` or `file`
    
-   With `dataFormat=MESSAGE`: `text`, `bytes`, `stream` or `file`
    
-   With `dataFormat=CXF_MESSAGE`: `pojo`, `text`, `bytes` or `stream`
    





 |
| **Producer output** | `list`, `null` or `unchanged` | 

POJO: a MessageContentsList with the return value of the operation first, then the out and holder parameters; null for a void operation, and the body unchanged for a one-way one. PAYLOAD: a CxfPayload of the soap:Body contents. RAW: the stream of the SOAP envelope of the response, read once. CXF\_MESSAGE: the SAAJ SOAPMessage.

-   With `dataFormat=PAYLOAD`: `pojo` (`org.apache.camel.component.cxf.common.CxfPayload`)
    
-   With `dataFormat=RAW`: `stream`
    
-   With `dataFormat=MESSAGE`: `stream`
    
-   With `dataFormat=CXF_MESSAGE`: `pojo` (`jakarta.xml.soap.SOAPMessage`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

The `serviceName` and `portName` are [QNames](http://en.wikipedia.org/wiki/QName), so if you provide them be sure to prefix them with their _{namespace}_ as shown in the examples above.

### Descriptions of the data formats

In Apache Camel, the Camel CXF component is the key to integrating routes with Web services. You can use the Camel CXF component to create a CXF endpoint, which can be used in either of the following ways:

-   **Consumer** — (at the start of a route) represents a Web service instance, which integrates with the route. The type of payload injected into the route depends on the value of the endpoint’s dataFormat option.
    
-   **Producer** — (at other points in the route) represents a WS client proxy, which converts the current exchange object into an operation invocation on a remote Web service. The format of the current exchange must match the endpoint’s dataFormat setting.
    

 
| DataFormat | Description |
| --- | --- |
| `POJO` | POJOs (Plain old Java objects) are the Java parameters to the method being invoked on the target server. Both Protocol and Logical JAX-WS handlers are supported. |
| `PAYLOAD` | `PAYLOAD` is the message payload (the contents of the `soap:body`) after message configuration in the CXF endpoint is applied. Only Protocol JAX-WS handler is supported. Logical JAX-WS handler is not supported. |
| `RAW` | `RAW` mode provides the raw message stream received from the transport layer. It is not possible to touch or change the stream, some of the CXF interceptors will be removed if you are using this kind of DataFormat, so you can’t see any soap headers after the Camel CXF consumer. JAX-WS handler is not supported. Note that `RAW` mode is equivalent to deprecated `MESSAGE` mode. |
| `CXF_MESSAGE` | `CXF_MESSAGE` allows for invoking the full capabilities of CXF interceptors by converting the message from the transport layer into a raw SOAP message |

You can determine the data format mode of an exchange by retrieving the exchange property, `CamelCXFDataFormat`. The exchange key constant is defined in `org.apache.camel.component.cxf.common.message.CxfConstants.DATA_FORMAT_PROPERTY`.

## HTTP Transport

When using CXF to host a SOAP-WS then CXF needs to integrate with an HTTP server.

When running in JEE application servers then a _Servlet_ transport can be used. When running in a Java standalone application then CXF has support for using Jetty or Undertow.

-   cxf-rt-transports-http-jetty JAR
    
-   cxf-rt-transports-http-undertow JAR
    

Using CXF with Spring Boot or Quarkus comes automatic integrated with the embedded HTTP server.

See more details in the [CXF Transport](https://cxf.apache.org/docs/http-transport.md) documentation.

### Camel JBang and Camel Main: the platform-http server

In Camel JBang (the Camel CLI), a cxf consumer is served on the platform-http server, the same Vert.x HTTP server (port, bind address, TLS and authentication of `camel.server.*`) that serves REST and platform-http routes. In a Camel Main application, add the `camel-cxf-platform-http` dependency (with `camel-platform-http-main`) to do the same. See [CXF Platform HTTP](others/cxf-platform-http.md).

The address of the consumer is then a path, served under `/services` (the `camel.cxf.path` option), as on Spring Boot (`cxf.path`) and Quarkus (`quarkus.cxf.path`):

```yaml
- route:
    from:
      uri: cxf:/orders
      parameters:
        wsdlURL: classpath:orders.wsdl
      steps:
        - to: direct:order
```

The service is at `http://localhost:8080/services/orders`. An address with a scheme and a host, such as `http://0.0.0.0:9000/orders`, fails when the route starts. The cxf producer still takes a full URL.

### Configuring HTTPS for the consumer

The `sslContextParameters` and `hostnameVerifier` options, and the `useGlobalSslContextParameters` option of the component, are for the producer only. The consumer does not use them, and logs a warning when `sslContextParameters` or `hostnameVerifier` is set on its endpoint. The TLS of the consumer is the TLS of the HTTP server that serves it:

-   On Spring Boot and Quarkus, the embedded HTTP server. Configure it there, for example with `server.ssl.*` on Spring Boot.
    
-   On the platform-http server of Camel JBang and Camel Main, the global SSL configuration: set `camel.ssl.enabled=true`, and the key store with `camel.ssl.keyStore` and `camel.ssl.keystorePassword`. The server uses it, unless `camel.server.useGlobalSslContextParameters=false` is set.
    
-   In a servlet container, the connector of the container.
    
-   In a standalone application, where the address is a full URL, the CXF HTTP engine (Undertow or Jetty) of the port.
    

For the CXF HTTP engine, set the `tlsServerParameters` of the port that the consumer uses. With `cxf-rt-transports-http-undertow`, in Spring XML (the `cxf:cxfEndpoint` element needs `camel-cxf-spring-soap`):

Spring XML

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:ctx="http://www.springframework.org/schema/context"
  xmlns:cxf="http://camel.apache.org/schema/cxf/jaxws"
  xmlns:httpu="http://cxf.apache.org/transports/http-undertow/configuration"
  xmlns:sec="http://cxf.apache.org/configuration/security"
  xsi:schemaLocation="
    http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
    http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
    http://camel.apache.org/schema/cxf/jaxws http://camel.apache.org/schema/cxf/jaxws/camel-cxf.xsd
    http://cxf.apache.org/transports/http-undertow/configuration http://cxf.apache.org/schemas/configuration/http-undertow.xsd
    http://cxf.apache.org/configuration/security http://cxf.apache.org/schemas/configuration/security.xsd
    ">

  <import resource="classpath:META-INF/cxf/cxf.xml" />

  <ctx:property-placeholder location="classpath:tls.properties" />

  <httpu:engine-factory bus="cxf">
    <httpu:engine port="8443">
      <httpu:tlsServerParameters>
        <sec:keyManagers keyPassword="${key.password}">
          <sec:keyStore type="PKCS12" password="${keyStore.password}" file="${keyStore.file}"/>
        </sec:keyManagers>
      </httpu:tlsServerParameters>
    </httpu:engine>
  </httpu:engine-factory>

  <cxf:cxfEndpoint id="orderService"
    address="https://0.0.0.0:8443/orders"
    serviceClass="com.company.OrderService" />
</beans>
```

The `tls.properties` file sets `keyStore.file` (a file path), `keyStore.password` and `key.password`. CXF parses the values as XML, so write an `&` in a password as `&amp;`.

The route then consumes from `cxf:bean:orderService`. When the address starts with `https` and there is no TLS configuration for the port, the route fails to start. When no engine is configured for the port, the error of Undertow is `Protocol mismatch for port 8443: engine’s protocol is http, the url protocol is https`.

### Configuring the HTTP client of the producer

The `cxf` producer sends its requests with the HTTP conduit of CXF. By default, the conduit waits 30 seconds to connect and 60 seconds for the reply. These are the `ConnectionTimeout` and `ReceiveTimeout` of the CXF `HTTPClientPolicy`. When a timeout expires, the exchange fails with a `java.net.http.HttpTimeoutException`, or with a CXF `Fault` caused by one.

To change them, write a `CxfConfigurer` and set it with the `cxfConfigurer` option. Its `configureClient` method receives the CXF `Client` when the producer starts:

_Java-only: setting the timeouts of the producer in a \`CxfConfigurer\`_

```java
public class TimeoutConfigurer implements CxfConfigurer {

    @Override
    public void configure(AbstractWSDLBasedEndpointFactory factoryBean) {
    }

    @Override
    public void configureClient(Client client) {
        HTTPConduit conduit = (HTTPConduit) client.getConduit();
        HTTPClientPolicy policy = new HTTPClientPolicy();
        policy.setConnectionTimeout(5000);
        policy.setReceiveTimeout(120000);
        conduit.setClient(policy);
    }

    @Override
    public void configureServer(Server server) {
    }
}
```

Bind it in the registry, for example as `timeoutConfigurer`, and refer to it from the endpoint: `cxf:bean:orderEndpoint?cxfConfigurer=#timeoutConfigurer`.

In Spring XML, an `http-conf:conduit` element does the same for the conduits that match its name. A `cxfConfigurer` overrides it:

```xml
<http-conf:conduit xmlns:http-conf="http://cxf.apache.org/transports/http/configuration" name="*.http-conduit">
    <http-conf:client ConnectionTimeout="5000" ReceiveTimeout="120000"/>
</http-conf:conduit>
```

To change the receive timeout of one request, put an `HTTPClientPolicy` in the request context. The request context is a `Map` in the `RequestContext` header (the constant `Client.REQUEST_CONTEXT`) or exchange property:

_Java-only: setting the receive timeout of one request_

```java
from("direct:order")
    .process(exchange -> {
        HTTPClientPolicy policy = new HTTPClientPolicy();
        policy.setReceiveTimeout(5000);
        Map<String, Object> requestContext = new HashMap<>();
        requestContext.put(HTTPClientPolicy.class.getName(), policy);
        exchange.getIn().setHeader(Client.REQUEST_CONTEXT, requestContext);
    })
    .to("cxf:bean:orderEndpoint");
```

The `HTTPClientPolicy` also controls chunking. By default, the conduit sends a request body larger than 4096 bytes with chunked transfer encoding. For a server that does not accept chunked requests, call `setAllowChunking(false)`, or raise the threshold with `setChunkingThreshold`.

The `continuationTimeout` option is not a timeout of the producer. It limits how long a `cxf` consumer waits for its route to complete.

For HTTPS, set the `sslContextParameters` and `hostnameVerifier` options of the endpoint, or configure the conduit as in the HTTPS example at the end of this page.

## WS-Security UsernameToken

The `wsSecurity` options set up a WS-Security UsernameToken without Java code. The producer sends a UsernameToken in the SOAP header of its requests, and the consumer rejects a request without a valid UsernameToken with a SOAP fault. With SOAP 1.1, the code of that fault is `SecurityError`, whatever the reason: no token, an unknown user, a wrong password, or another password type than `wsSecurityPasswordType`. The fault does not tell the client which check failed.

The options need the `org.apache.cxf:cxf-rt-ws-security` dependency of the CXF version that Camel uses, which `camel-cxf-soap` does not bring by itself. The Camel CLI adds it: `camel run` downloads it when a cxf endpoint sets `wsSecurityUsername`, `wsSecurityPassword`, `wsSecurityCallbackHandler` or `wsSecurityCredentials`, and `camel export` adds it to the project (on Quarkus as `io.quarkiverse.cxf:quarkus-cxf-rt-ws-security`).

A WSDL with a WS-SecurityPolicy (a `wsp:Policy` with `sp:` assertions) also needs `cxf-rt-ws-security`, even when no `wsSecurity` option is set: this dependency is what handles the `sp:` assertions. Without it, CXF logs `No assertion builder for type …​ registered`, and the call fails with `None of the policy alternatives can be satisfied`. A policy with a `TransportBinding` and an `HttpsToken` also needs an `https` address: over `http` the policy fails with `Not an HTTPs connection`.

> **Note**
> The `username` and `password` options are for HTTP Basic authentication, not for WS-Security.

  
| Option | Producer | Consumer |
| --- | --- | --- |
| `wsSecurityUsername` | The user name to send. | The one user that is accepted. |
| `wsSecurityPassword` | The password to send. | The password of that user. |
| `wsSecurityPasswordType` | `Text` (default) sends a PasswordText, `Digest` a PasswordDigest. Not used when the WSDL has a WS-SecurityPolicy. | The password type that is required. Not used when the WSDL has a WS-SecurityPolicy. |
| `wsSecurityCredentials` | Not used. | A `java.util.Map` bean of user name to password, to accept more than one user. The map is copied when the consumer starts: use `wsSecurityCallbackHandler` for users that change at runtime. |
| `wsSecurityCallbackHandler` | A `CallbackHandler` bean that sets the password, instead of `wsSecurityPassword`. | A `CallbackHandler` bean that looks up the password of any user, for example from a vault. |

When the WSDL of the service has a WS-SecurityPolicy, the policy decides how the UsernameToken is sent and checked, including the password type, and the options give the user name, the password and the callback handler to the policy. When the WSDL has no WS-SecurityPolicy, or there is no WSDL, the endpoint adds the CXF `WSS4JOutInterceptor` (producer) or `WSS4JInInterceptor` (consumer) for the UsernameToken.

The consumer sets the authenticated user in the `CamelAuthentication` header, as a `javax.security.auth.Subject`.

The options are not supported with `dataFormat=RAW`, as CXF does not process the SOAP envelope in this mode.

> **Warning**
> A UsernameToken with a plain text password must only be sent over HTTPS. `Digest` is no replacement for HTTPS: it uses SHA-1, and the consumer needs the plain password to check it.

A consumer that accepts two users with a PasswordDigest:

```yaml
- beans:
    - name: users
      type: java.util.HashMap
      properties:
        alice: "{{alice.password}}"
        bob: "{{bob.password}}"
- route:
    from:
      uri: cxf://https://0.0.0.0:8443/orders
      parameters:
        wsdlURL: classpath:orders.wsdl
        dataFormat: PAYLOAD
        wsSecurityCredentials: "#bean:users"
        wsSecurityPasswordType: Digest
      steps:
        - log: "Order request from ${header.CamelAuthentication}"
```

The endpoint has no option for the certificate of this `https` address. In a standalone application, the TLS of port 8443 comes from the CXF HTTP engine, and the route does not start without it. In Camel JBang, on Spring Boot and on Quarkus, use a path as the address instead, such as `cxf:/orders`: the TLS is then that of the embedded HTTP server. See [Configuring HTTPS for the consumer](#_configuring_https_for_the_consumer).

A producer that calls this service:

```yaml
- route:
    from:
      uri: direct:getOrder
      steps:
        - to:
            uri: cxf://https://orders.example.com/orders
            parameters:
              wsdlURL: classpath:orders.wsdl
              dataFormat: PAYLOAD
              defaultOperationName: getOrder
              wsSecurityUsername: alice
              wsSecurityPassword: "{{alice.password}}"
              wsSecurityPasswordType: Digest
```

Other WS-Security features, such as a Timestamp, a signature or encryption, are set up with the CXF properties in `properties.*`, or with CXF interceptors or a `cxfConfigurer` in Java code. A value of `properties.*` that is a `#bean:name` reference is resolved from the registry, for example `properties.security.callback-handler=#bean:myCallbackHandler`. A plain `#name` is not resolved.

## Usage

### RAW Mode

Attachments are not supported as it does not process the message at all.

### CXF\_MESSAGE Mode

MTOM is supported, and Attachments can be retrieved by Camel Message APIs mentioned above. Note that when receiving a multipart (i.e., MTOM) message, the default ``SOAPMessag`e to `String`` converter will provide the complete multipart payload on the body. If you require just the SOAP XML as a String, you can set the message body with `message.getSOAPPart()`, and the Camel converter can do the rest of the work for you.

The message body that a producer sends, and the reply of a consumer, is a `SOAPMessage` or a `javax.xml.transform.Source` of the whole SOAP envelope. Any other body, such as the envelope as a `String`, `byte[]`, `InputStream` or DOM `Document`, is converted to a `DOMSource`; a body that cannot be converted fails the exchange (a SOAP fault for a consumer).

### Streaming Support in PAYLOAD mode

The Camel CXF component now supports streaming of incoming messages when using PAYLOAD mode. Previously, the incoming messages would have been completely DOM parsed. For large messages, this is time-consuming and uses a significant amount of memory. The incoming messages can remain as a `javax.xml.transform.Source` while being routed and, if nothing modifies the payload, can then be directly streamed out to the target destination. For common "simple proxy" use cases (example: `from("cxf:…​").to("cxf:…​")`), this can provide very significant performance increases as well as significantly lowered memory requirements.

However, there are cases where streaming may not be appropriate or desired. Due to the streaming nature, invalid incoming XML may not be caught until later in the processing chain. Also, certain actions may require the message to be DOM parsed anyway (like WS-Security or message tracing and such) in which case, the advantages of the streaming are limited. At this point, there are two ways to control the streaming:

-   Endpoint property: you can add `allowStreaming=false` as an endpoint property to turn the streaming on/off.
    
-   Component property: the `CxfComponent` object also has an `allowStreaming` property that can set the default for endpoints created from that component.
    

Global system property: you can add a system property of `org.apache.camel.component.cxf.streaming` to `false` to turn it off. That sets the global default, but setting the endpoint property above will override this value for that endpoint.

### Using the generic CXF Dispatch mode

The Camel CXF component supports the generic [CXF dispatch mode](https://cxf.apache.org/docs/jax-ws-dispatch-api.md) that can transport messages of arbitrary structures (i.e., not bound to a specific XML schema). To use this mode, you omit specifying the `wsdlURL` and `serviceClass` attributes of the CXF endpoint.

-   Java (Quarkus)
    
-   XML (Spring)
    

```java
import org.apache.camel.component.cxf.common.DataFormat;
import org.apache.camel.component.cxf.jaxws.CxfEndpoint;
import jakarta.enterprise.context.SessionScoped;
import jakarta.enterprise.inject.Produces;
import jakarta.inject.Named;

...

@Produces
@SessionScoped
@Named
CxfEndpoint dispatchEndpoint() {
    final CxfEndpoint result = new CxfEndpoint();
    result.setDataFormat(DataFormat.PAYLOAD);
    result.setAddress("/SoapAnyPort");
    return result;
}
```

```xml
<cxf:cxfEndpoint id="dispatchEndpoint" address="http://localhost:9000/SoapContext/SoapAnyPort">
    <cxf:properties>
        <entry key="dataFormat" value="PAYLOAD"/>
    </cxf:properties>
</cxf:cxfEndpoint>
```

It is noted that the default CXF dispatch client does not send a specific `SOAPAction` header. Therefore, when the target service requires a specific `SOAPAction` value, it is supplied in the Camel header using the key `SOAPAction` (case-insensitive).

#### How to enable CXF’s LoggingOutInterceptor in RAW mode

CXF’s `org.apache.cxf.ext.logging.LoggingOutInterceptor` (from `cxf-rt-features-logging`) writes the outbound message that goes on the wire to the log. It logs through SLF4J at `INFO` level, to a logger named `org.apache.cxf.services.<port type>.<event type>`, for example `org.apache.cxf.services.HelloService.RESP_OUT`.

In `RAW` mode, Camel removes the interceptors of most phases, including `PRE_STREAM` where this interceptor runs. Camel keeps `org.apache.cxf.ext.logging.LoggingOutInterceptor` though, so add it to the out interceptors of the endpoint as it is. Its constructor takes no phase.

The class `org.apache.cxf.interceptor.LoggingOutInterceptor` of older examples is no longer in CXF 4.

_Java-only: configuring `LoggingOutInterceptor` for RAW mode_

```java
import java.util.List;
import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.component.cxf.common.DataFormat;
import org.apache.camel.component.cxf.jaxws.CxfEndpoint;
import org.apache.cxf.ext.logging.LoggingOutInterceptor;
import jakarta.enterprise.context.SessionScoped;
import jakarta.enterprise.inject.Produces;
import jakarta.inject.Named;

...

@Produces
@SessionScoped
@Named
CxfEndpoint soapMtomEnabledServerPayloadModeEndpoint() {
    final CxfEndpoint result = new CxfEndpoint();
    result.setServiceClass(HelloService.class);
    result.setDataFormat(DataFormat.RAW);
    result.setOutInterceptors(List.of(new LoggingOutInterceptor()));
    result.setAddress("/helloworld");
    return result;
}
```

The same configuration in Spring XML:

```xml
<bean id="loggingOutInterceptor" class="org.apache.cxf.ext.logging.LoggingOutInterceptor"/>

<cxf:cxfEndpoint id="serviceEndpoint" address="http://localhost:${LoggingInterceptorInMessageModeTest.port2}/LoggingInterceptorInMessageModeTest/helloworld"
    serviceClass="org.apache.camel.component.cxf.HelloService">
    <cxf:outInterceptors>
        <ref bean="loggingOutInterceptor"/>
    </cxf:outInterceptors>
    <cxf:properties>
        <entry key="dataFormat" value="RAW"/>
    </cxf:properties>
</cxf:cxfEndpoint>
```

### HTTP headers of the reply

The `cxf` consumer returns the headers of the reply message as HTTP response headers, except the ones the `headerFilterStrategy` filters, such as the `Camel*` headers. The headers of the request stay on the message unless the route removes them, so the consumer also leaves out the common HTTP request headers, such as `Authorization`, `Cookie`, `Host`, `User-Agent` and the `Accept` and `If-*` headers (the same list as `platform-http`), compared without regard to case.

The other headers are returned, both the ones the route set for the reply and the other headers of the request, such as a custom `X-` header, as well as the headers that a producer in the route received, for example from a backend service. A route that should not return them removes them before the reply, for example with `removeHeaders`:

-   Java
    
-   XML
    
-   YAML
    

```java
from("cxf:bean:serviceEndpoint")
    .to("cxf:bean:backendEndpoint")
    .removeHeaders("X-*")
    .setHeader("X-Reply", constant("done"));
```

```xml
<route>
    <from uri="cxf:bean:serviceEndpoint"/>
    <to uri="cxf:bean:backendEndpoint"/>
    <removeHeaders pattern="X-*"/>
    <setHeader name="X-Reply">
        <constant>done</constant>
    </setHeader>
</route>
```

```yaml
- route:
    from:
      uri: cxf:bean:serviceEndpoint
      steps:
        - to:
            uri: cxf:bean:backendEndpoint
        - removeHeaders:
            pattern: "X-*"
        - setHeader:
            name: X-Reply
            constant:
              expression: done
```

To return one of the common request headers anyway, set it under another name, or set the `cxfBinding` option to a subclass of `DefaultCxfBinding` that overrides `isHttpRequestHeader`. The `cxf` producer sends the headers of the message to the service, the common request headers such as `Authorization` included.

### HTTP headers of the request

The `cxf` producer sends the headers of the message as HTTP request headers, except the ones the `headerFilterStrategy` filters. The default `CxfHeaderFilterStrategy` filters these headers, compared without regard to case:

-   headers whose name starts with `Camel` or `camel`
    
-   `Content-Type` and `Content-Length`
    
-   `Cache-Control`, `Connection`, `Date`, `Pragma`, `Trailer`, `Transfer-Encoding`, `Upgrade`, `Via` and `Warning`
    
-   `RequestContext`, `ResponseContext` and `org.apache.cxf.message.Message.PROTOCOL_HEADERS`
    

All other headers with a value are sent. These include the headers that came with the message from the consumer, such as the headers of a JMS message, or of an incoming HTTP request.

To filter more headers, set your own `CxfHeaderFilterStrategy` with the `headerFilterStrategy` option. The `outFilterPattern` is a regular expression that must match the whole header name. It applies in addition to the default filters:

_Java-only: a CxfHeaderFilterStrategy that also filters the JMS and X-Internal headers_

```java
import org.apache.camel.component.cxf.transport.header.CxfHeaderFilterStrategy;

CxfHeaderFilterStrategy filter = new CxfHeaderFilterStrategy();
filter.setOutFilterPattern("(?i)(JMS|X-Internal-).*");
getContext().getRegistry().bind("myCxfHeaderFilter", filter);

from("jms:queue:orders")
    .to("cxf:bean:orderService?headerFilterStrategy=#myCxfHeaderFilter");
```

To filter exact header names, add them with `filter.getOutFilter().add("Authorization")`. Setting `outFilter` replaces the default names, and setting `outFilterStartsWith` replaces the default `Camel` and `camel` prefixes.

### Description of CxfHeaderFilterStrategy options

There are _in-band_ and _out-of-band_ on-the-wire headers from the perspective of a JAXWS WSDL-first developer.

The _in-band_ headers are headers that are explicitly defined as part of the WSDL binding contract for an endpoint such as SOAP headers.

The _out-of-band_ headers are headers that are serialized over the wire, but are not explicitly part of the WSDL binding contract.

Headers relaying/filtering is bi-directional.

When a route has a CXF endpoint and the developer needs to have on-the-wire headers, such as SOAP headers, be relayed along the route to be consumed say by another JAXWS endpoint, a `CxfHeaderFilterStrategy` instance should be set on the CXF endpoint, then `relayHeaders` property of the `CxfHeaderFilterStrategy` instance should be set to `true`, which is the default value. Plus, the `CxfHeaderFilterStrategy` instance also holds a list of `MessageHeaderFilter` interface, which decides if a specific header will be relayed or not.

Take a look at the tests that show how you’d be able to relay/drop headers here:

[CxfMessageHeadersRelayTest](https://github.com/apache/camel/blob/main/components/camel-cxf/camel-cxf-spring-soap/src/test/java/org/apache/camel/component/cxf/soap/headers/CxfMessageHeadersRelayTest.java)

-   The `relayHeaders=true` expresses an intent to relay the headers. The actual decision on whether a given header is relayed is delegated to a pluggable instance that implements the `MessageHeaderFilter` interface. A concrete implementation of `MessageHeaderFilter` will be consulted to decide if a header needs to be relayed or not. There is already an implementation of `SoapMessageHeaderFilter` which binds itself to well-known SOAP name spaces. If there is a header on the wire whose name space is unknown to the runtime, the header will be simply relayed.
    
-   `POJO` and `PAYLOAD` modes are supported. In `POJO` mode, only out-of-band message headers are available for filtering as the in-band headers have been processed and removed from the header list by CXF. The in-band headers are incorporated into the `MessageContentList` in POJO mode. The Camel CXF component does make any attempt to remove the in-band headers from the `MessageContentList`. If filtering of in-band headers is required, please use `PAYLOAD` mode or plug in a (pretty straightforward) CXF interceptor/JAXWS Handler to the CXF endpoint. Here is an example of configuring the `CxfHeaderFilterStrategy`.
    

_XML-only: Spring bean definition for CxfHeaderFilterStrategy_

```xml
<bean id="dropAllMessageHeadersStrategy" class="org.apache.camel.component.cxf.transport.header.CxfHeaderFilterStrategy">

    <!--  Set relayHeaders to false to drop all SOAP headers -->
    <property name="relayHeaders" value="false"/>

</bean>
```

Then, your endpoint can reference the `CxfHeaderFilterStrategy`:

-   Java
    
-   XML
    
-   YAML
    

```java
from("cxf:bean:routerNoRelayEndpoint?headerFilterStrategy=#dropAllMessageHeadersStrategy")
    .to("cxf:bean:serviceNoRelayEndpoint?headerFilterStrategy=#dropAllMessageHeadersStrategy");
```

```xml
<route>
    <from uri="cxf:bean:routerNoRelayEndpoint?headerFilterStrategy=#dropAllMessageHeadersStrategy"/>
    <to uri="cxf:bean:serviceNoRelayEndpoint?headerFilterStrategy=#dropAllMessageHeadersStrategy"/>
</route>
```

```yaml
- route:
    from:
      uri: cxf:bean:routerNoRelayEndpoint
      parameters:
        headerFilterStrategy: "#dropAllMessageHeadersStrategy"
      steps:
        - to:
            uri: cxf:bean:serviceNoRelayEndpoint
            parameters:
              headerFilterStrategy: "#dropAllMessageHeadersStrategy"
```

-   You can plug in your own `MessageHeaderFilter` implementations overriding or adding additional ones to the list of relays. To override a preloaded relay instance, make sure that your `MessageHeaderFilter` implementation services the same name spaces as the one you are looking to override.
    

Here is an example of configuring user defined Message Header Filters:

```xml
<bean id="customMessageFilterStrategy" class="org.apache.camel.component.cxf.transport.header.CxfHeaderFilterStrategy">
    <property name="messageHeaderFilters">
        <list>
            <!--  SoapMessageHeaderFilter is the built-in filter.  It can be removed by omitting it. -->
            <bean class="org.apache.camel.component.cxf.transport.header.SoapMessageHeaderFilter"/>

            <!--  Add custom filter here -->
            <bean class="org.apache.camel.component.cxf.soap.headers.CustomHeaderFilter"/>
        </list>
    </property>
</bean>
```

-   In addition to `relayHeaders`, the following properties can be configured in `CxfHeaderFilterStrategy`.
    

  
| Name | Required | Description |
| --- | --- | --- |
| `relayHeaders` | No | All message headers will be processed by Message Header Filters _Type_: `boolean` _Default_: `true` |
| `relayAllMessageHeaders` | No | All message headers will be propagated (without processing by Message Header Filters) _Type_: `boolean` _Default_: `false` |
| `allowFilterNamespaceClash` | No | If two filters overlap in activation namespace, the property controls how it should be handled. If the value is `true`, last one wins. If the value is `false`, it will throw an exception _Type_: `boolean` _Default_: `false` |

### How CXF chooses its logging framework

CXF picks its logger when it starts, in this order:

1.  the class named by the system property `org.apache.cxf.Logger`;
    
2.  the class named in a classpath file `META-INF/cxf/org.apache.cxf.Logger` (one line, the fully qualified class name);
    
3.  `org.apache.cxf.common.logging.Slf4jLogger`, when SLF4J is on the classpath with a binding (not the NOP or JDK14 binding);
    
4.  otherwise `java.util.logging`.
    

So when the application has an SLF4J binding, such as Logback or `log4j-slf4j2-impl` for Log4j 2, CXF logs through SLF4J without any configuration. CXF 4 has no `Log4jLogger` class any more.

### How to let Camel CXF response start with xml processing instruction

If you are using some SOAP client such as PHP, you will get this kind of error because CXF doesn’t add the XML processing instruction `<?xml version="1.0" encoding="utf-8"?>`:

Error:sendSms: SoapFault exception: \[Client\] looks like we got no XML document in \[...\]

To resolve this issue, you need to tell `StaxOutInterceptor` to write the XML start document for you, as in the [WriteXmlDeclarationInterceptor](https://github.com/apache/camel/blob/main/components/camel-cxf/camel-cxf-soap/src/test/java/org/apache/camel/component/cxf/jaxws/WriteXmlDeclarationInterceptor.java) below:

_Java-only: CXF interceptor to force XML declaration in response_

```java
public class WriteXmlDeclarationInterceptor extends AbstractPhaseInterceptor<SoapMessage> {
    public WriteXmlDeclarationInterceptor() {
        super(Phase.PRE_STREAM);
        addBefore(StaxOutInterceptor.class.getName());
    }

    public void handleMessage(SoapMessage message) throws Fault {
        message.put("org.apache.cxf.stax.force-start-document", Boolean.TRUE);
    }

}
```

As an alternative, you can add a message header for it as demonstrated in [CxfConsumerTest](https://github.com/apache/camel/blob/main/components/camel-cxf/camel-cxf-soap/src/test/java/org/apache/camel/component/cxf/jaxws/CxfConsumerTest.java#L62):

_Java-only: forcing XML declaration via response context header_

```java
 // set up the response context which force start document
 Map<String, Object> map = new HashMap<String, Object>();
 map.put("org.apache.cxf.stax.force-start-document", Boolean.TRUE);
 exchange.getMessage().setHeader(Client.RESPONSE_CONTEXT, map);
```

### Configure the CXF endpoints with Spring

The `cxf:cxfEndpoint` element of the `[http://camel.apache.org/schema/cxf/jaxws](http://camel.apache.org/schema/cxf/jaxws)` namespace is in the `camel-cxf-spring-soap` JAR. Add that dependency to use the Spring XML below. The `rsServer` and `rsClient` elements of the CXF REST component are in `camel-cxf-spring-rest`.

You can configure the CXF endpoint with the Spring configuration file shown below, and you can also embed the endpoint into the `camelContext` tags. When you are invoking the service endpoint, you can set the `CamelCxfOperationName` and `CamelCxfOperationNamespace` headers to explicitly state which operation you are calling.

_XML-only: Spring XML configuration with CXF endpoint beans and Camel route_

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:cxf="http://camel.apache.org/schema/cxf/jaxws"
        xsi:schemaLocation="
        http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
        http://camel.apache.org/schema/cxf/jaxws http://camel.apache.org/schema/cxf/jaxws/camel-cxf.xsd
        http://camel.apache.org/schema/spring http://camel.apache.org/schema/spring/camel-spring.xsd">
     <cxf:cxfEndpoint id="routerEndpoint" address="http://localhost:9003/CamelContext/RouterPort"
            serviceClass="org.apache.hello_world_soap_http.GreeterImpl"/>
     <cxf:cxfEndpoint id="serviceEndpoint" address="http://localhost:9000/SoapContext/SoapPort"
            wsdlURL="testutils/hello_world.wsdl"
            serviceClass="org.apache.hello_world_soap_http.Greeter"
            endpointName="s:SoapPort"
            serviceName="s:SOAPService"
        xmlns:s="http://apache.org/hello_world_soap_http" />
     <camelContext id="camel" xmlns="http://camel.apache.org/schema/spring">
       <route>
         <from uri="cxf:bean:routerEndpoint" />
         <to uri="cxf:bean:serviceEndpoint" />
       </route>
    </camelContext>
  </beans>
```

Be sure to include the JAX-WS `schemaLocation` attribute specified on the root `beans` element. This allows CXF to validate the file and is required. Also note the namespace declarations at the end of the `<cxf:cxfEndpoint/>` tag. These declarations are required because the combined `{namespace}localName` syntax is presently not supported for this tag’s attribute values.

The `cxf:cxfEndpoint` element supports many additional attributes:

 
| Name | Value |
| --- | --- |
| `PortName` | The endpoint name this service is implementing, it maps to the `wsdl:port@name`. In the format of `ns:PORT_NAME` where `ns` is a namespace prefix valid at this scope. |
| `serviceName` | The service name this service is implementing, it maps to the `wsdl:service@name`. In the format of `ns:SERVICE_NAME` where `ns` is a namespace prefix valid at this scope. |
| `wsdlURL` | The location of the WSDL. Can be on the classpath, file system, or be hosted remotely. |
| `bindingId` | The `bindingId` for the service model to use. |
| `address` | The service publish address. |
| `bus` | The bus name that will be used in the JAX-WS endpoint. |
| `serviceClass` | The class name of the SEI (Service Endpoint Interface) class which could have JSR181 annotation or not. |

It also supports many child elements:

 
| Name | Value |
| --- | --- |
| `cxf:inInterceptors` | The incoming interceptors for this endpoint. A list of `<bean>` or `<ref>`. |
| `cxf:inFaultInterceptors` | The incoming fault interceptors for this endpoint. A list of `<bean>` or `<ref>`. |
| `cxf:outInterceptors` | The outgoing interceptors for this endpoint. A list of `<bean>` or `<ref>`. |
| `cxf:outFaultInterceptors` | The outgoing fault interceptors for this endpoint. A list of `<bean>` or `<ref>`. |
| `cxf:properties` | A properties map which should be supplied to the JAX-WS endpoint. See below. |
| `cxf:handlers` | A JAX-WS handler list which should be supplied to the JAX-WS endpoint. See below. |
| `cxf:dataBinding` | You can specify which `DataBinding` will be used in the endpoint. This can be supplied using the Spring `<bean class="MyDataBinding"/>` syntax. |
| `cxf:binding` | You can specify the `BindingFactory` for this endpoint to use. This can be supplied using the Spring `<bean class="MyBindingFactory"/>` syntax. |
| `cxf:features` | The features that hold the interceptors for this endpoint. A list of beans or refs |
| `cxf:schemaLocations` | The schema locations for endpoint to use. A list of schemaLocations |
| `cxf:serviceFactory` | The service factory for this endpoint to use. This can be supplied using the Spring `<bean class="MyServiceFactory"/>` syntax |

For example, to turn on WS-Addressing for an endpoint, add the feature to its `cxf:features`. The feature comes from the `org.apache.cxf:cxf-rt-ws-addr` JAR, which you add to the dependencies.

```xml
<cxf:cxfEndpoint id="routerEndpoint" address="http://localhost:9000/SoapContext/SoapPort"
    serviceClass="org.apache.hello_world_soap_http.Greeter">
    <cxf:features>
        <wsa:addressing xmlns:wsa="http://cxf.apache.org/ws/addressing"/>
    </cxf:features>
</cxf:cxfEndpoint>
```

A feature applies to the endpoint that declares it: put it on the endpoint of the `from` for the service side, and on the endpoint of the `to` for the client side.

You can find more advanced examples that show how to provide interceptors, properties and handlers on the CXF [JAX-WS Configuration page](http://cxf.apache.org/docs/jax-ws-configuration.md).

> **Note**
> You can use `cxf:properties` to set the Camel CXF endpoint’s dataFormat and setDefaultBus properties from spring configuration file.
>
> ```xml
> <cxf:cxfEndpoint id="testEndpoint" address="http://localhost:9000/router"
>      serviceClass="org.apache.camel.component.cxf.HelloService"
>      endpointName="s:HelloPort"
>      serviceName="s:HelloService"
>      xmlns:s="http://www.example.com/test">
>      <cxf:properties>
>        <entry key="dataFormat" value="RAW"/>
>        <entry key="setDefaultBus" value="true"/>
>      </cxf:properties>
>    </cxf:cxfEndpoint>
> ```

## Examples

### How to consume a message from a Camel CXF endpoint in POJO data format

The Camel CXF endpoint consumer POJO data format is based on the [CXF invoker](http://cxf.apache.org/docs/invokers.md), so the message header has a property with the name of `CamelCxfOperationName` and the message body is a list of the SEI operation parameters.

Having simple java web service interface:

_Java-only: JAX-WS web service interface definition_

```java
package org.apache.camel.component.cxf.soap.server;

import jakarta.jws.WebService;

@WebService(targetNamespace = "http://server.soap.cxf.component.camel.apache.org/", name = "TextService", serviceName = "TextService")
public interface TextService {

    String upperCase(String text);

    String lowerCase(String text);
}
```

We can then create the simplest CXF service (note we didn’t specify the `POJO` mode, as it is the default mode) as follows:

_Java-only: CXF POJO mode with `MessageContentsList` processing_

```java
from("cxf:textServiceResponseFromRoute?serviceClass=org.apache.camel.component.cxf.soap.server.TextService&address=/text-route")
    .process(exchange -> {
        String operation = (String) exchange.getIn().getHeader("CamelCxfOperationName");
        String inputArg = ((MessageContentsList) exchange.getIn().getBody()).get(0).toString();
        String result = null;
        if (operation.equals("upperCase")) {
            result = inputArg.toUpperCase();
        } else if (operation.equals("lowerCase")) {
            result = inputArg.toLowerCase();
        }
        exchange.getIn().setBody(result);
    });
```

Converting the `MessageContentsList` body to a type, such as with `convertBodyTo` or as the parameter of a bean method, converts one of its elements: the first non-null element that is of that type, or that a type converter can convert to it. With several parameters, this can be another parameter than the one you want. Take the parameter from the list by its index instead, such as `${body[1]}` in Simple, or `list.get(1)` in Java.

### How to prepare the message for the Camel CXF endpoint in POJO data format

The Camel CXF endpoint producer is based on the [CXF client API](https://github.com/apache/cxf/blob/master/core/src/main/java/org/apache/cxf/endpoint/Client.java). First, you need to specify the operation name in the message header, then add the method parameters to a list, and initialize the message with this parameter list. The response message’s body is a messageContentsList, you can get the result from that list.

A `List` (or another `Collection`) or an `Object[]` body holds the parameters. Any other body, such as a `String` or a `byte[]`, is the one parameter of the operation: a `String` with a comma is not split into several parameters.

For a document-literal wrapped operation, the parameters are the children of the request wrapper element, such as the `String` of the `greetMe` operation, not the wrapper object (the generated `GreetMe` class). To send the wrapper object, set `wrapped=true` on the endpoint. Only the request is in wrapped form: the reply is a `MessageContentsList` with the return value of the operation either way, not the response wrapper object (`GreetMeResponse`). A wrapper object sent while `wrapped` is false fails with an `IllegalArgumentException` that names the operation and its parameter types.

If you don’t specify the operation name in the message header, `CxfProducer` will try to use the `defaultOperationName` from `CxfEndpoint`, if there is no `defaultOperationName` set on `CxfEndpoint`, it invokes the first operation that CXF returns for the service, in an order that is not the order of the WSDL or of the service class. When the service has more than one operation, the producer logs a WARN once in this case.

The `CamelCxfOperationName` and `CamelCxfOperationNamespace` headers replaced the `operationName` and `operationNamespace` headers. The producer does not read the former names: it logs a WARN once when one of them is set without its replacement, and does not send them to the service as HTTP headers.

If you want to get the object array from the message body, you can get the body using `message.getBody(Object[].class)`, as shown in [CxfProducerRouterTest.testInvokingSimpleServerWithParams](https://github.com/apache/camel/blob/main/components/camel-cxf/camel-cxf-soap/src/test/java/org/apache/camel/component/cxf/jaxws/CxfProducerRouterTest.java#L117):

_Java-only: preparing and sending a POJO mode request with \`ProducerTemplate\`_

```java
Exchange senderExchange = new DefaultExchange(context, ExchangePattern.InOut);
final List<String> params = new ArrayList<>();
// Prepare the request message for the camel-cxf procedure
params.add(TEST_MESSAGE);
senderExchange.getIn().setBody(params);
senderExchange.getIn().setHeader("CamelCxfOperationName", ECHO_OPERATION);

Exchange exchange = template.send("direct:EndpointA", senderExchange);

org.apache.camel.Message out = exchange.getMessage();
// The response message's body is a MessageContentsList which first element is the return value of the operation,
// If there are some holder parameters, the holder parameter will be filled in the reset of List.
// The result will be extracted from the MessageContentsList with the String class type
MessageContentsList result = (MessageContentsList) out.getBody();
LOG.info("Received output text: " + result.get(0));
Map<String, Object> responseContext = CastUtils.cast((Map<?, ?>) out.getHeader(Client.RESPONSE_CONTEXT));
assertNotNull(responseContext);
assertEquals("UTF-8", responseContext.get(org.apache.cxf.message.Message.ENCODING),
        "We should get the response context here");
assertEquals("echo " + TEST_MESSAGE, result.get(0), "Reply body on Camel is wrong");
```

### How to consume a message from a Camel CXF endpoint in PAYLOAD data format

`PAYLOAD` means that you process the payload from the SOAP envelope as a native CxfPayload. `Message.getBody()` will return a `org.apache.camel.component.cxf.common.CxfPayload` object, with getters for SOAP message headers and the SOAP body.

See [CxfConsumerPayloadTest](https://github.com/apache/camel/blob/main/components/camel-cxf/camel-cxf-soap/src/test/java/org/apache/camel/component/cxf/jaxws/CxfConsumerPayloadTest.java#L68):

_Java-only: consuming and processing CXF PAYLOAD with `CxfPayload` API_

```java
from(simpleEndpointURI + "&dataFormat=PAYLOAD").to("log:info").process(exchange -> {
    CxfPayload<SoapHeader> requestPayload = exchange.getIn().getBody(CxfPayload.class);
    List<Source> inElements = requestPayload.getBodySources();
    List<Source> outElements = new ArrayList<>();
    String request = exchange.getIn().getBody(String.class);
    XmlConverter converter = new XmlConverter();
    String documentString = ECHO_RESPONSE;

    Element in = new XmlConverter().toDOMElement(inElements.get(0));
    if (!in.getNamespaceURI().equals(ELEMENT_NAMESPACE)) {
        throw new IllegalArgumentException("Wrong element namespace");
    }
    if (in.getLocalName().equals("echoBoolean")) {
        documentString = ECHO_BOOLEAN_RESPONSE;
        checkRequest("ECHO_BOOLEAN_REQUEST", request);
    } else {
        documentString = ECHO_RESPONSE;
        checkRequest("ECHO_REQUEST", request);
    }
    Document outDocument = converter.toDOMDocument(documentString, exchange);
    outElements.add(new DOMSource(outDocument.getDocumentElement()));
    CxfPayload<SoapHeader> responsePayload = new CxfPayload<>(null, outElements, null);
    exchange.getMessage().setBody(responsePayload);
});
```

### How to get and set SOAP headers in POJO mode

`POJO` means that the data format is a _"list of Java objects"_ when the Camel CXF endpoint produces or consumes Camel exchanges. Even though Camel exposes the message body as POJOs in this mode, Camel CXF still provides access to read and write SOAP headers. However, since CXF interceptors remove in-band SOAP headers from the header list, after they have been processed, only out-of-band SOAP headers are available to Camel CXF in POJO mode.

The following example illustrates how to get/set SOAP headers. Suppose we have a route that forwards from one Camel CXF endpoint to another. That is, `SOAP Client → Camel → CXF service`. We can attach two processors to obtain/insert SOAP headers at (1) before a request goes out to the CXF service and (2) before the response comes back to the SOAP Client. Processors (1) and (2) in this example are `InsertRequestOutHeaderProcessor` and `InsertResponseOutHeaderProcessor`. Our route looks like this:

-   Java
    
-   XML
    
-   YAML
    

```java
from("cxf:bean:routerRelayEndpointWithInsertion")
    .process(new InsertRequestOutHeaderProcessor())
    .to("cxf:bean:serviceRelayEndpointWithInsertion")
    .process(new InsertResponseOutHeaderProcessor());
```

```xml
<route>
    <from uri="cxf:bean:routerRelayEndpointWithInsertion"/>
    <process ref="InsertRequestOutHeaderProcessor" />
    <to uri="cxf:bean:serviceRelayEndpointWithInsertion"/>
    <process ref="InsertResponseOutHeaderProcessor" />
</route>
```

```yaml
- route:
    from:
      uri: cxf:bean:routerRelayEndpointWithInsertion
      steps:
        - process:
            ref: InsertRequestOutHeaderProcessor
        - to:
            uri: cxf:bean:serviceRelayEndpointWithInsertion
        - process:
            ref: InsertResponseOutHeaderProcessor
```

SOAP headers are propagated to and from Camel Message headers. The Camel message header name is `org.apache.cxf.headers.Header.list` which is a constant defined in CXF (`org.apache.cxf.headers.Header.HEADER_LIST`). The header value is a List of CXF `SoapHeader` objects (`org.apache.cxf.binding.soap.SoapHeader`). The following snippet is the `InsertResponseOutHeaderProcessor` (that inserts a new SOAP header in the response message). The way to access SOAP headers in both `InsertResponseOutHeaderProcessor` and `InsertRequestOutHeaderProcessor` are actually the same. The only difference between the two processors is setting the direction of the inserted SOAP header.

You can find the `InsertResponseOutHeaderProcessor` example in [CxfMessageHeadersRelayTest](https://github.com/apache/camel/blob/main/components/camel-cxf/camel-cxf-spring-soap/src/test/java/org/apache/camel/component/cxf/soap/headers/CxfMessageHeadersRelayTest.java#L731):

_Java-only: Processor that inserts an out-of-band SOAP header into the response_

```java
public static class InsertResponseOutHeaderProcessor implements Processor {

    public void process(Exchange exchange) throws Exception {
        List<SoapHeader> soapHeaders = CastUtils.cast((List<?>)exchange.getIn().getHeader(Header.HEADER_LIST));

        // Insert a new header
        String xml = "<?xml version=\"1.0\" encoding=\"utf-8\"?><outofbandHeader "
            + "xmlns=\"http://cxf.apache.org/outofband/Header\" hdrAttribute=\"testHdrAttribute\" "
            + "xmlns:soap=\"http://schemas.xmlsoap.org/soap/envelope/\" soap:mustUnderstand=\"1\">"
            + "<name>New_testOobHeader</name><value>New_testOobHeaderValue</value></outofbandHeader>";
        SoapHeader newHeader = new SoapHeader(soapHeaders.get(0).getName(),
                       DOMUtils.readXml(new StringReader(xml)).getDocumentElement());
        // make sure the direction is OUT since it is a response message.
        newHeader.setDirection(Direction.DIRECTION_OUT);
        //newHeader.setMustUnderstand(false);
        soapHeaders.add(newHeader);

    }

}
```

A message that did not come from a `cxf` consumer has no SOAP header list, for example a request built in a route that starts from `direct` or a timer. Create the list and set it as the `Header.HEADER_LIST` header before the `cxf` producer. The producer sends each `SoapHeader` in the list as a SOAP header of the request, unless the `headerFilterStrategy` drops it (see `relayHeaders` in the CxfHeaderFilterStrategy options):

_Java-only: adding a SOAP header to a new request in POJO mode_

```java
from("direct:start")
    .process(exchange -> {
        String xml = "<AuthHeader xmlns=\"http://example.com/auth\"><user>camel</user></AuthHeader>";
        SoapHeader authHeader = new SoapHeader(new QName("http://example.com/auth", "AuthHeader"),
                DOMUtils.readXml(new StringReader(xml)).getDocumentElement());
        List<SoapHeader> soapHeaders = new ArrayList<>();
        soapHeaders.add(authHeader);
        exchange.getIn().setHeader(Header.HEADER_LIST, soapHeaders);
    })
    .to("cxf:bean:serviceEndpoint");
```

### How to get and set SOAP headers in PAYLOAD mode

We’ve already shown how to access the SOAP message as `CxfPayload` object in PAYLOAD mode in the section [How to consume a message from a Camel CXF endpoint in PAYLOAD data format](#_how_to_consume_a_message_from_a_camel_cxf_endpoint_in_payload_data_format).

Once you obtain a `CxfPayload` object, you can invoke the `CxfPayload.getHeaders()` method that returns a List of DOM Elements (SOAP headers).

For example, see [CxfPayLoadSoapHeaderTest](https://github.com/apache/camel/blob/main/components/camel-cxf/camel-cxf-soap/src/test/java/org/apache/camel/component/cxf/jaxws/CxfPayLoadSoapHeaderTest.java#L53):

_Java-only: accessing SOAP headers from `CxfPayload` in PAYLOAD mode_

```java
from(getRouterEndpointURI()).process(exchange -> {
    CxfPayload<SoapHeader> payload = exchange.getIn().getBody(CxfPayload.class);
    List<Source> elements = payload.getBodySources();
    assertNotNull(elements, "We should get the elements here");
    assertEquals(1, elements.size(), "Get the wrong elements size");

    Element el = new XmlConverter().toDOMElement(elements.get(0));
    elements.set(0, new DOMSource(el));
    assertEquals("http://camel.apache.org/pizza/types",
            el.getNamespaceURI(), "Get the wrong namespace URI");

    List<SoapHeader> headers = payload.getHeaders();
    assertNotNull(headers, "We should get the headers here");
    assertEquals(1, headers.size(), "Get the wrong headers size");
    assertEquals("http://camel.apache.org/pizza/types",
            ((Element) (headers.get(0).getObject())).getNamespaceURI(), "Get the wrong namespace URI");
    headers = exchange.getIn().getHeader(Header.HEADER_LIST, List.class);
    assertNotNull(headers, "We should get the headers here");
    assertEquals(1, headers.size(), "Get the wrong headers size");
    assertEquals("http://camel.apache.org/pizza/types",
            ((Element) (headers.get(0).getObject())).getNamespaceURI(), "Get the wrong namespace URI");
})
.to(getServiceEndpointURI());
```

You can also use the same way as described in subchapter "How to get and set SOAP headers in POJO mode" to set or get the SOAP headers. So, you can use the header `org.apache.cxf.headers.Header.list` to get and set a list of SOAP headers.This does also mean that if you have a route that forwards from one Camel CXF endpoint to another (`SOAP Client → Camel → CXF service`), now also the SOAP headers sent by the SOAP client are forwarded to the CXF service. If you do not want that these headers are forwarded, you have to remove them in the Camel header `org.apache.cxf.headers.Header.list`.

### SOAP headers are not available in RAW mode

SOAP headers are not available in RAW mode as SOAP processing is skipped.

### How to throw a SOAP Fault from Camel

If you are using a Camel CXF endpoint to consume the SOAP request, you may need to throw the SOAP Fault from the camel context.  
Basically, you set the `SoapFault` as the message body to do that; it works for `POJO`, `PAYLOAD` and `RAW` data format.  
You can define the soap fault as shown in [CxfCustomizedExceptionTest](https://github.com/apache/camel/blob/main/components/camel-cxf/camel-cxf-soap/src/test/java/org/apache/camel/component/cxf/jaxws/CxfCustomizedExceptionTest.java#L65):

_Java-only: creating a `SoapFault` with detail text_

```java
SOAP_FAULT = new SoapFault(EXCEPTION_MESSAGE, SoapFault.FAULT_CODE_CLIENT);
Element detail = SOAP_FAULT.getOrCreateDetail();
Document doc = detail.getOwnerDocument();
Text tn = doc.createTextNode(DETAIL_TEXT);
detail.appendChild(tn);
```

Then throw it as you like:

_Java-only: setting a SOAP fault as the message body_

```java
from(routerEndpointURI).process(exchange -> exchange.getMessage().setBody(SOAP_FAULT));
```

In the `PAYLOAD` data format, the route can also reply with the SOAP Fault element itself, as a `String`, a DOM `Document` or `Element`, or a `CxfPayload`. A `Fault` element in the SOAP 1.1 or SOAP 1.2 envelope namespace is sent to the client as a SOAP fault (HTTP status 500), with its fault code, fault string (or reason) and detail:

```yaml
- route:
    from:
      uri: cxf://http://localhost:9000/orders
      parameters:
        wsdlURL: classpath:wsdl/orders.wsdl
        dataFormat: PAYLOAD
      steps:
        - setBody:
            constant:
              expression: '<soap:Fault xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"><faultcode>soap:Client</faultcode><faultstring>No such order</faultstring></soap:Fault>'
```

If your CXF endpoint is working in the `RAW` data format, you could set the SOAP Fault message in the message body and set the response code in the message header as demonstrated by [CxfMessageStreamExceptionTest](https://github.com/apache/camel/blob/main/components/camel-cxf/camel-cxf-soap/src/test/java/org/apache/camel/component/cxf/jaxws/CxfMessageStreamExceptionTest.java#L43):

_Java-only: setting SOAP fault response body and HTTP status code in RAW mode_

```java
from(routerEndpointURI)
    .process(exchange -> {
        Message out = exchange.getMessage();
        out.setBody(this.getClass().getResourceAsStream("SoapFaultMessage.xml"));
        out.setHeader(org.apache.cxf.message.Message.RESPONSE_CODE, 500);
    });
```

Same for using POJO data format. You can set the SOAPFault on the _OUT_ body.

When the route fails, the consumer also replies with a SOAP fault, built from the exception. With `muteException=true` (the default), the fault string is `Exchange processing failed`, unless the exception is a CXF `Fault` or has the `@WebFault` annotation of the service. To send a normal reply instead, handle the exception, with `onException(…​).handled(true)` or `doTry` and `doCatch`, and set the reply as the body: the response object in `POJO` mode, the payload in `PAYLOAD` mode, or the SOAP envelope in `RAW` mode.

### SOAP faults returned to the producer

When the service replies with a SOAP fault, the `cxf` producer fails the exchange with the fault as its exception. The route does not continue after the producer, and the error handler of the route handles the exception, as any other exception.

The type of the exception depends on the fault:

-   A fault that the `serviceClass` declares, as a `wsdl:fault` of the operation with a generated exception class, arrives as that exception class. Its `getFaultInfo()` method gives the detail of the fault as an object.
    
-   Otherwise, for example for a fault that the service class does not declare, the exception is a `org.apache.cxf.binding.soap.SoapFault`. Its `getFaultCode()` gives the fault code as a `QName`, `getMessage()` the fault string, and `getDetail()` the `detail` element as a DOM `Element`.
    

Catch the fault with `doTry` and `doCatch`, or with `onException`:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:order")
    .doTry()
        .to("cxf:bean:orderEndpoint")
    .doCatch(SoapFault.class)
        .log("SOAP fault ${exception.faultCode}: ${exception.message}")
        .setBody(simple("${exception.message}"))
    .end();
```

```xml
<route>
    <from uri="direct:order"/>
    <doTry>
        <to uri="cxf:bean:orderEndpoint"/>
        <doCatch>
            <exception>org.apache.cxf.binding.soap.SoapFault</exception>
            <log message="SOAP fault ${exception.faultCode}: ${exception.message}"/>
            <setBody>
                <simple>${exception.message}</simple>
            </setBody>
        </doCatch>
    </doTry>
</route>
```

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - doTry:
            steps:
              - to:
                  uri: cxf:bean:orderEndpoint
              - doCatch:
                  exception:
                    - org.apache.cxf.binding.soap.SoapFault
                  steps:
                    - log:
                        message: "SOAP fault ${exception.faultCode}: ${exception.message}"
                    - setBody:
                        expression:
                          simple:
                            expression: "${exception.message}"
```

In Java code, the caught fault is in the `CamelExceptionCaught` exchange property:

_Java-only: reading the detail of a caught SOAP fault_

```java
SoapFault fault = exchange.getProperty(ExchangePropertyKey.EXCEPTION_CAUGHT, SoapFault.class);
Element detail = fault.getDetail();
```

### How to propagate a Camel CXF endpoint’s request and response context

[CXF client API](https://github.com/apache/cxf/blob/master/core/src/main/java/org/apache/cxf/endpoint/Client.java) provides a way to invoke the operation with request and response context. If you are using a Camel CXF endpoint producer to invoke the outside web service, you can set the request context and get response context with the following code:

_Java-only: setting request context and reading response context via \`ProducerTemplate\`_

```java
CxfExchange exchange = (CxfExchange)template.send(getJaxwsEndpointUri(), ex -> {
    final List<String> params = new ArrayList<String>();
    params.add(TEST_MESSAGE);
    Map<String, Object> requestContext = new HashMap<String, Object>();
    requestContext.put(BindingProvider.ENDPOINT_ADDRESS_PROPERTY, JAXWS_SERVER_ADDRESS);
    ex.getIn().setBody(params);
    ex.getIn().setHeader(Client.REQUEST_CONTEXT, requestContext);
    ex.getIn().setHeader("CamelCxfOperationName", GREET_ME_OPERATION);
});
org.apache.camel.Message out = exchange.getMessage();
// The output is an object array, the first element of the array is the return value
Object\[\] output = out.getBody(Object\[\].class);
LOG.info("Received output text: " + output\[0\]);
// Get the response context form outMessage
Map<String, Object> responseContext = CastUtils.cast((Map)out.getHeader(Client.RESPONSE_CONTEXT));
assertNotNull(responseContext);
assertEquals("Get the wrong wsdl operation name", "{http://apache.org/hello_world_soap_http}greetMe",
    responseContext.get("javax.xml.ws.wsdl.operation").toString());
```

### Attachment Support

### POJO Mode

Message Transmission Optimization Mechanism (MTOM) is supported if enabled - check the example in Payload Mode for enabling MTOM. Since attachments are marshalled and unmarshalled into POJOs, the attachments should be retrieved from the Apache Camel message body (as a parameter list), and it isn’t possible to retrieve attachments by Camel Message API

_Java-only: retrieving an attachment by ID from the exchange_

```java
DataHandler handler = Exchange.getIn(AttachmentMessage.class).getAttachment("id");
```

### Payload Mode

Message Transmission Optimization Mechanism (MTOM) is supported by this Mode. Attachments can be retrieved by Camel Message APIs mentioned above. SOAP with Attachment (SwA) is supported and attachments can be retrieved. SwA is the default (same as setting the CXF endpoint property `mtomEnabled` to `false`).

To enable MTOM, set the CXF endpoint property `mtomEnabled` to `true`.

You can produce a Camel message with attachment to send to a CXF endpoint in Payload mode.

_Java-only: sending and receiving MTOM attachments via \`ProducerTemplate\`_

```java
Exchange exchange = context.createProducerTemplate().send("direct:testEndpoint", ex -> {
    ex.setPattern(ExchangePattern.InOut);
    List<Source> elements = new ArrayList<Source>();
    elements.add(new DOMSource(DOMUtils.readXml(new StringReader(MtomTestHelper.REQ_MESSAGE)).getDocumentElement()));
    CxfPayload<SoapHeader> body = new CxfPayload<SoapHeader>(new ArrayList<SoapHeader>(),
        elements, null);
    ex.getIn().setBody(body);
    ex.getIn(AttachmentMessage.class).addAttachment(MtomTestHelper.REQ_PHOTO_CID,
        new DataHandler(new ByteArrayDataSource(MtomTestHelper.REQ_PHOTO_DATA, "application/octet-stream")));
    ex.getIn(AttachmentMessage.class).addAttachment(MtomTestHelper.REQ_IMAGE_CID,
        new DataHandler(new ByteArrayDataSource(MtomTestHelper.requestJpeg, "image/jpeg")));
});

// process response

CxfPayload<SoapHeader> out = exchange.getMessage().getBody(CxfPayload.class);
assertEquals(1, out.getBody().size());

Map<String, String> ns = new HashMap<>();
ns.put("ns", MtomTestHelper.SERVICE_TYPES_NS);
ns.put("xop", MtomTestHelper.XOP_NS);

XPathUtils xu = new XPathUtils(ns);
Element oute = new XmlConverter().toDOMElement(out.getBody().get(0));
Element ele = (Element) xu.getValue("//ns:DetailResponse/ns:photo/xop:Include", oute,
                XPathConstants.NODE);
String photoId = ele.getAttribute("href").substring(4); // skip "cid:"

ele = (Element) xu.getValue("//ns:DetailResponse/ns:image/xop:Include", oute,
                XPathConstants.NODE);
String imageId = ele.getAttribute("href").substring(4); // skip "cid:"

DataHandler dr = exchange.getMessage(AttachmentMessage.class).getAttachment(decodingReference(photoId));
assertEquals("application/octet-stream", dr.getContentType());
assertArrayEquals(MtomTestHelper.RESP_PHOTO_DATA, IOUtils.readBytesFromStream(dr.getInputStream()));

dr = exchange.getMessage(AttachmentMessage.class).getAttachment(decodingReference(imageId));
assertEquals("image/jpeg", dr.getContentType());

BufferedImage image = ImageIO.read(dr.getInputStream());
assertEquals(560, image.getWidth());
assertEquals(300, image.getHeight());
```

You can also consume a Camel message received from a CXF endpoint in Payload mode. The [CxfMtomConsumerPayloadModeTest](https://github.com/apache/camel/blob/main/components/camel-cxf/camel-cxf-spring-soap/src/test/java/org/apache/camel/component/cxf/mtom/CxfMtomConsumerPayloadModeTest.java#L97) illustrates how this works:

_Java-only: Processor that verifies and responds to MTOM requests_

```java
public static class MyProcessor implements Processor {

    @Override
    @SuppressWarnings("unchecked")
    public void process(Exchange exchange) throws Exception {
        CxfPayload<SoapHeader> in = exchange.getIn().getBody(CxfPayload.class);

        // verify request
        assertEquals(1, in.getBody().size());

        Map<String, String> ns = new HashMap<>();
        ns.put("ns", MtomTestHelper.SERVICE_TYPES_NS);
        ns.put("xop", MtomTestHelper.XOP_NS);

        XPathUtils xu = new XPathUtils(ns);
        Element body = new XmlConverter().toDOMElement(in.getBody().get(0));
        Element ele = (Element) xu.getValue("//ns:Detail/ns:photo/xop:Include", body,
                XPathConstants.NODE);
        String photoId = ele.getAttribute("href").substring(4); // skip "cid:"
        assertEquals(MtomTestHelper.REQ_PHOTO_CID, photoId);

        ele = (Element) xu.getValue("//ns:Detail/ns:image/xop:Include", body,
                XPathConstants.NODE);
        String imageId = ele.getAttribute("href").substring(4); // skip "cid:"
        assertEquals(MtomTestHelper.REQ_IMAGE_CID, imageId);

        DataHandler dr = exchange.getIn(AttachmentMessage.class).getAttachment(photoId);
        assertEquals("application/octet-stream", dr.getContentType());
        assertArrayEquals(MtomTestHelper.REQ_PHOTO_DATA, IOUtils.readBytesFromStream(dr.getInputStream()));

        dr = exchange.getIn(AttachmentMessage.class).getAttachment(imageId);
        assertEquals("image/jpeg", dr.getContentType());
        assertArrayEquals(MtomTestHelper.requestJpeg, IOUtils.readBytesFromStream(dr.getInputStream()));

        // create response
        List<Source> elements = new ArrayList<>();
        elements.add(new DOMSource(StaxUtils.read(new StringReader(MtomTestHelper.RESP_MESSAGE)).getDocumentElement()));
        CxfPayload<SoapHeader> sbody = new CxfPayload<>(
                new ArrayList<SoapHeader>(),
                elements, null);
        exchange.getMessage().setBody(sbody);
        exchange.getMessage(AttachmentMessage.class).addAttachment(MtomTestHelper.RESP_PHOTO_CID,
                new DataHandler(new ByteArrayDataSource(MtomTestHelper.RESP_PHOTO_DATA, "application/octet-stream")));

        exchange.getMessage(AttachmentMessage.class).addAttachment(MtomTestHelper.RESP_IMAGE_CID,
                new DataHandler(new ByteArrayDataSource(MtomTestHelper.responseJpeg, "image/jpeg")));

    }
}
```

### How can I get the remote connection IP address from the camel-cxf consumer ?

You can access the CXF Message by using the key of `CamelCxfMessage` from message header, and you can get the `ServletRequest` instance from the CXF message, then you can get the remote connection IP easily.

Here is the code snippet:

_Java-only: accessing the CXF message to get the remote IP address_

```java
org.apache.cxf.message.Message cxfMessage = exchange.getIn().getHeader(
        "CamelCxfMessage", org.apache.cxf.message.Message.class);
ServletRequest request = (ServletRequest) cxfMessage.get("HTTP.REQUEST");
String remoteAddress = request.getRemoteAddr();
```

## How to switch the CXF producer between HTTP and HTTPS without touching the Spring configuration?

You can find general information on how to secure the HTTP client of CXF with HTTPS in the [Apache CXF Client HTTP transport documentation](http://cxf.apache.org/docs/client-http-transport-including-ssl-support.md).

The `http:conduit` configures the HTTP client that a Camel CXF producer uses to call the web service. Here a conduit sets up TLS, and an external properties file holds the environment-specific settings, in Spring XML:

Spring XML

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:ctx="http://www.springframework.org/schema/context"
  xmlns:camel="http://camel.apache.org/schema/spring"
  xmlns:camel-cxf="http://camel.apache.org/schema/cxf/jaxws"
  xmlns:http="http://cxf.apache.org/transports/http/configuration"
  xmlns:sec="http://cxf.apache.org/configuration/security"
  xsi:schemaLocation="
    http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
    http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
    http://camel.apache.org/schema/spring http://camel.apache.org/schema/spring/camel-spring.xsd
    http://camel.apache.org/schema/cxf/jaxws http://camel.apache.org/schema/cxf/jaxws/camel-cxf.xsd
    http://cxf.apache.org/transports/http/configuration http://cxf.apache.org/schemas/configuration/http-conf.xsd
    http://cxf.apache.org/configuration/security http://cxf.apache.org/schemas/configuration/security.xsd
    ">

  <import resource="classpath:META-INF/cxf/cxf.xml" />

  <ctx:property-placeholder location="classpath:orderEntry.cfg" />

  <camel-cxf:cxfEndpoint id="orderEntryEndpoint"
    address="${endpointUri}"
    serviceClass="com.company.product.OrderEntryService"
    endpointName="ssp:OrderEntry"
    serviceName="ssp:OrderEntryService"
    wsdlURL="META-INF/orderEntry/orderEntry.wsdl"
    xmlns:ssp="http://www.company.com/product/orderEntry/service/1" />

  <http:conduit name="{http://www.company.com/product/orderEntry/service/1}OrderEntry.http-conduit">
    <http:tlsClientParameters>
      <sec:trustManagers>
        <sec:keyStore type="JKS" password="${trustStore.password}" file="${trustStore.file}"/>
      </sec:trustManagers>
    </http:tlsClientParameters>
  </http:conduit>

  <camel:camelContext trace="true">
    <camel:routeBuilder ref="orderEntryRoute" />
  </camel:camelContext>

  <bean id="orderEntryRoute" class="com.company.product.OrderEntryRoute" />
</beans>
```

The environment specific configurations are externalized into a properties file:

**orderEntry.cfg**

```properties
endpointUri=https://localhost:8181/OrderEntry
trustStore.password=password
trustStore.file=etc/myApp.ts
```

With this configuration, your Camel CXF producer connects with HTTPS to the web service provider.

The conduit has no `cipherSuitesFilter`, so the client uses the cipher suites that the JVM enables by default. Do not set `disableCNCheck="true"` outside of tests: it turns off the check that the host name matches the certificate of the server.

If you need to change the protocol to HTTP, maybe for tracing/debugging reasons, change the `endpointUri` property in your properties file to e.g. `http://localhost:8080/OrderEntry`. CXF then sends the requests over plain HTTP.

Without Spring XML, the `sslContextParameters` and `hostnameVerifier` options of the endpoint configure TLS for the producer.