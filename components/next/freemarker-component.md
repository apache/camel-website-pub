# Freemarker

**Since Camel 2.10**

**Only producer is supported**

The **freemarker:** component allows for processing a message using a [FreeMarker](http://freemarker.org/) template. This can be ideal when using Templating to generate responses for requests.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-freemarker</artifactId>
    <version>x.x.x</version> <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

freemarker:templateName\[?options\]

Where **templateName** is the classpath-local URI of the template to invoke; or the complete URL of the remote template (e.g.: `file://folder/myfile.ftl`).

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

The Freemarker component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowContextMapAll** (producer) | Whether the data model that the producer builds from the exchange also has the exchange, in, request, out, response, exchangeProperty, exchangeProperties and camelContext entries. If false, it has only the body, header, headers, variable, variables and exception entries. Enabling it gives the template the whole Exchange and CamelContext API. The default for the endpoints of the component. | false | boolean |
| **contentCache** (producer) | Whether the endpoints of the component cache their template, unless the contentCache option of the endpoint says otherwise. The producer reads a resourceUri with a scheme, such as classpath: or file:, once and keeps its content. A resourceUri without a scheme is loaded by FreeMarker, whose template cache checks whether the template changed once templateUpdateDelay has passed. If false, FreeMarker caches no templates and the producer reads the template on each exchange. | true | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **localizedLookup** (producer) | Whether FreeMarker looks for a localized variant of a template first: for foo.ftl and the locale en\_US, the default locale of the JVM, it tries foo\_en\_US.ftl, foo\_en.ftl and then foo.ftl. Only for the templates that FreeMarker loads, which are a resourceUri without a scheme and the templates of #include and #import. Not used when the configuration option is set. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **configuration** (advanced) | The freemarker.template.Configuration for the endpoints of the component, each of which uses a copy (clone) of it. If not set, the component creates one with incompatible improvements 2.3.34 and a template loader that loads the templates through Camel, from the classpath unless the name has a scheme such as file:, and applies localizedLookup. |  | Configuration |
| **allowTemplateFromHeader** (security) | Whether the producer reads the CamelFreemarkerResourceUri, CamelFreemarkerTemplate and CamelFreemarkerDataModel headers. If false, the producer ignores all three headers. A template from a header uses the SAFER class resolver of FreeMarker for the ?new built-in, unless the Configuration has a class resolver other than the default, and can do all else that FreeMarker allows, such as calling the methods of the objects in the data model and including other templates. The CamelFreemarkerResourceUri header can name any resource, such as a file or an http URL, and selects only the template: the options of the endpoint stay as they are. Enable it only when the route sets these headers, not a message sender. | false | boolean |

## Endpoint Options

The Freemarker endpoint is configured using URI syntax:

freemarker:resourceUri

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **resourceUri** (producer) | **Required** Path to the resource. You can prefix with: classpath, file, http, ref, or bean. classpath, file and http load the resource using these protocols (classpath is default). ref will lookup the resource in the registry. bean will call a method on a bean to be used as the resource. For bean you can specify the method name after dot, eg bean:myBean.myMethod. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowContextMapAll** (producer) | Sets whether the context map should allow access to all details. By default only the message body and headers can be accessed. This option can be enabled for full access to the current Exchange and CamelContext. Doing so imposes a potential security risk as this opens access to the full power of CamelContext API. | false | boolean |
| **configuration** (producer) | The freemarker.template.Configuration that the endpoint uses, in place of the copy of the Configuration of the component. FreeMarker uses it as it is: the templateUpdateDelay and localizedLookup options, and the template cache that contentCache=false turns off, are not applied to it. |  | Configuration |
| **contentCache** (producer) | Sets whether to use resource content cache or not. | true | boolean |
| **encoding** (producer) | The name of the character encoding (charset) that FreeMarker uses to read the template of resourceUri, for example UTF-8. If not set, FreeMarker uses the default encoding of the Configuration, which is the default charset of the JVM unless set otherwise. A resourceUri with a scheme, such as classpath: or file:, is read by the producer, with this encoding, or the default charset of the JVM if not set. Also used for the template that the CamelFreemarkerResourceUri header names, but not for the CamelFreemarkerTemplate header, which is already text. |  | String |
| **templateUpdateDelay** (producer) | The number of seconds after which FreeMarker checks again whether a cached template changed, and reloads it if so (the template update delay of the Configuration). 0 checks the template for changes on every use. If not set, or negative, the delay of the Configuration is kept, which is 5 seconds unless set otherwise. Only used when contentCache is true, and only for a resourceUri without a scheme: the producer reads a resourceUri with a scheme, such as classpath: or file:, once and does not check it for changes. Not applied to a Configuration that the configuration option of the endpoint sets. |  | Integer |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **allowTemplateFromHeader** (security) | Whether the producer reads the CamelFreemarkerResourceUri, CamelFreemarkerTemplate and CamelFreemarkerDataModel headers. If false, the producer ignores all three headers. A template from a header uses the SAFER class resolver of FreeMarker for the ?new built-in, unless the Configuration has a class resolver other than the default, and can do all else that FreeMarker allows, such as calling the methods of the objects in the data model and including other templates. The CamelFreemarkerResourceUri header can name any resource, such as a file or an http URL, and selects only the template: the options of the endpoint stay as they are. Enable it only when the route sets these headers, not a message sender. | false | boolean |

## Message Headers

The Freemarker component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelFreemarkerResourceUri** (producer) Constant: [`FREEMARKER_RESOURCE_URI`](https://javadoc.io/doc/org.apache.camel/camel-freemarker/latest/org/apache/camel/component/freemarker/FreemarkerConstants.html#FREEMARKER_RESOURCE_URI) | The URI of a template that the producer renders in place of the template of resourceUri, in the same form as resourceUri (a path on the classpath, or a URI with a scheme such as file: or http:). Only used when allowTemplateFromHeader is true. The producer removes the header and renders that template with the options of this endpoint: the whole value is the name of the template, so it cannot set endpoint options. A URI with a scheme is read on each exchange, without the content cache. The text of a CamelFreemarkerTemplate header is rendered instead if one is set. |  | String |
| **CamelFreemarkerTemplate** (producer) Constant: [`FREEMARKER_TEMPLATE`](https://javadoc.io/doc/org.apache.camel/camel-freemarker/latest/org/apache/camel/component/freemarker/FreemarkerConstants.html#FREEMARKER_TEMPLATE) | The text of a FreeMarker template that the producer renders in place of the template of resourceUri. Only used when allowTemplateFromHeader is true. The producer parses it on each exchange, without caching, and removes the header after reading it. |  | String |
| **CamelFreemarkerDataModel** (producer) Constant: [`FREEMARKER_DATA_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-freemarker/latest/org/apache/camel/component/freemarker/FreemarkerConstants.html#FREEMARKER_DATA_MODEL) | The data model that the template reads, in place of the Map that the producer builds from the exchange with the body, the headers and the other entries: a java.util.Map with String keys or a JavaBean, whose entries or properties are the top-level variables of the template. Only used when allowTemplateFromHeader is true. The producer does not remove the header. |  | Object |

## Message Body

The message body at each side of the Freemarker component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The template gets the body as body, as it is: text, or a Map, a List or a POJO to read from; convert bytes or a stream to a String first, and no body fails ${body} unless it is written ${body!}. The template is the resource, or the CamelFreemarkerTemplate or CamelFreemarkerResourceUri header with allowTemplateFromHeader=true, and never the body. |
| **Producer output** | `text` (`java.lang.String`) | The text the template writes, also when it is JSON or XML: unmarshal it to read its fields. The headers are kept. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Headers

Headers set during the FreeMarker evaluation are returned to the message and added as headers. This provides a mechanism for the FreeMarker component to return values to the Message.

For example, set the header value of `fruit` in the FreeMarker template (`request` is only available when the endpoint has `allowContextMapAll=true`):

${request.setHeader('fruit', 'Apple')}

The header, `fruit`, is now accessible from the `message.out.headers`.

## Usage

### FreeMarker Context

Camel will provide exchange information in the FreeMarker context (just a `Map`). The `Exchange` is transferred as: The `body`, `header`, `headers`, `variable`, `variables` and `exception` entries are always there; the others only when the endpoint has `allowContextMapAll=true`.

 
| key | value |
| --- | --- |
| `body` | The In message body. |
| `header`, `headers` | The headers of the In message. |
| `variable`, `variables` | The variables. |
| `exception` | The exception of the `Exchange`, if any. |
| `in`, `request` | The In message (only with `allowContextMapAll=true`). |
| `out`, `response` | The Out message (only with `allowContextMapAll=true`, and only for the InOut message exchange pattern). |
| `exchange` | The `Exchange` itself (only with `allowContextMapAll=true`). |
| `exchangeProperty`, `exchangeProperties` | The `Exchange` properties (only with `allowContextMapAll=true`). |
| `camelContext` | The Camel Context (only with `allowContextMapAll=true`). |

You can set up your custom FreeMarker context in the message header with the key "**CamelFreemarkerDataModel**" just like this

_Java-only: setting a custom FreeMarker data model via headers_

```java
Map<String, Object> variableMap = new HashMap<String, Object>();
variableMap.put("headers", headersMap);
variableMap.put("body", "Monday");
variableMap.put("exchange", exchange);
exchange.getIn().setHeader("CamelFreemarkerDataModel", variableMap);
```

### Hot reloading

A `resourceUri` with a scheme, such as `file:` or `classpath:`, is by default **not** hot reloadable: Camel caches the content. If you set `contentCache=false`, then Camel does not cache the resource and hot reloading is thus enabled. This scenario can be used in development.

A `resourceUri` without a scheme is loaded by FreeMarker itself, which checks whether the template has changed at most every `templateUpdateDelay` seconds (5 by default, 0 checks on every use), also with `contentCache=true`.

### Large output

The template is rendered into a `String`, which becomes the message body, so the whole output is held in memory. For a very large output, such as a report over many records, render it in parts: split the data, render each part with the template, and append each result to the file with `file:…​?fileExist=Append`.

### Dynamic templates

Camel provides two headers by which you can define a different resource location for a template or the template content itself. If any of these headers is set, and the endpoint has `allowTemplateFromHeader=true`, then Camel uses this over the endpoint configured resource. This allows you to provide a dynamic template at runtime.

-   `CamelFreemarkerTemplate` holds the text of the template.
    
-   `CamelFreemarkerResourceUri` names the template resource, in the same form as `resourceUri`. The endpoint renders that template with its own options: the whole value is the name of the template, so it cannot set endpoint options, and no other endpoint is created. A resource with a scheme, such as `file:` or `http:`, is read on each exchange. When both headers are set, the text of `CamelFreemarkerTemplate` is used.
    

A template from one of these headers uses the `SAFER_RESOLVER` class resolver of FreeMarker for the `?new` built-in, which does not instantiate the `ObjectConstructor`, `Execute` and `JythonRuntime` classes of FreeMarker. When the `Configuration` has a class resolver other than the default one, that class resolver is used instead. The templates of `resourceUri` use the class resolver of the `Configuration` as before.

Such a template can still do all else that FreeMarker allows, such as calling the methods of the objects in the data model and including other templates. Enable `allowTemplateFromHeader` only when the route sets these headers, not a message sender.

## Examples

For example, you could use something like:

-   Java
    
-   XML
    
-   YAML
    

```java
from("activemq:My.Queue")
    .to("freemarker:com/acme/MyResponse.ftl");
```

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <to uri="freemarker:com/acme/MyResponse.ftl"/>
</route>
```

```yaml
- route:
    from:
      uri: activemq:My.Queue
      steps:
        - to:
            uri: freemarker:com/acme/MyResponse.ftl
```

To use a FreeMarker template to formulate a response for a message for InOut message exchanges (where there is a `JMSReplyTo` header).

If you want to use InOnly and consume the message and send it to another destination, you could use:

-   Java
    
-   XML
    
-   YAML
    

```java
from("activemq:My.Queue")
    .to("freemarker:com/acme/MyResponse.ftl")
    .to("activemq:Another.Queue");
```

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <to uri="freemarker:com/acme/MyResponse.ftl"/>
  <to uri="activemq:Another.Queue"/>
</route>
```

```yaml
- route:
    from:
      uri: activemq:My.Queue
      steps:
        - to:
            uri: freemarker:com/acme/MyResponse.ftl
        - to:
            uri: activemq:Another.Queue
```

And to disable the content cache, e.g., for development usage where the `.ftl` template should be hot reloaded:

-   Java
    
-   XML
    
-   YAML
    

```java
from("activemq:My.Queue")
    .to("freemarker:com/acme/MyResponse.ftl?contentCache=false")
    .to("activemq:Another.Queue");
```

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <to uri="freemarker:com/acme/MyResponse.ftl?contentCache=false"/>
  <to uri="activemq:Another.Queue"/>
</route>
```

```yaml
- route:
    from:
      uri: activemq:My.Queue
      steps:
        - to:
            uri: freemarker:com/acme/MyResponse.ftl
            parameters:
              contentCache: false
        - to:
            uri: activemq:Another.Queue
```

And a file-based resource:

-   Java
    
-   XML
    
-   YAML
    

```java
from("activemq:My.Queue")
    .to("freemarker:file://myfolder/MyResponse.ftl?contentCache=false")
    .to("activemq:Another.Queue");
```

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <to uri="freemarker:file://myfolder/MyResponse.ftl?contentCache=false"/>
  <to uri="activemq:Another.Queue"/>
</route>
```

```yaml
- route:
    from:
      uri: activemq:My.Queue
      steps:
        - to:
            uri: freemarker:file://myfolder/MyResponse.ftl
            parameters:
              contentCache: false
        - to:
            uri: activemq:Another.Queue
```

It’s possible to specify what template the component should use dynamically via a header, so for example:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:in")
    .setHeader("CamelFreemarkerResourceUri").constant("path/to/my/template.ftl")
    .to("freemarker:dummy?allowTemplateFromHeader=true");
```

```xml
<route>
  <from uri="direct:in"/>
  <setHeader name="CamelFreemarkerResourceUri">
    <constant>path/to/my/template.ftl</constant>
  </setHeader>
  <to uri="freemarker:dummy?allowTemplateFromHeader=true"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:in
      steps:
        - setHeader:
            name: CamelFreemarkerResourceUri
            expression:
              constant:
                expression: path/to/my/template.ftl
        - to:
            uri: freemarker:dummy
            parameters:
              allowTemplateFromHeader: true
```

### The Email Example

In this sample, we want to use FreeMarker templating for an order confirmation email. The email template is laid out in FreeMarker as:

Dear ${headers.lastName}, ${headers.firstName}

Thanks for the order of ${headers.item}.

Regards Camel Riders Bookstore
${body}