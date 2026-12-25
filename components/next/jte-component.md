# JTE

**Since Camel 4.4**

**Only producer is supported**

The **jte:** component allows for processing a message using a [JTE](https://jte.gg/) template. The JTE is a Java Template Engine, which means you write templates that resemble Java code, which in fact gets transformed into .java source files that gets compiled to have very fast performance.

Only use this component if you are familiar with Java programming.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jte</artifactId>
    <version>x.x.x</version> <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

jte:templateName\[?options\]

Where **templateName** is the classpath-local URI of the template to invoke; or the complete URL of the remote template (e.g.: `file://folder/myfile.jte`).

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

The JTE component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowContextMapAll** (producer) | Sets whether the context map should allow access to all details. By default only the message body and headers can be accessed. This option can be enabled for full access to the current Exchange and CamelContext. Doing so imposes a potential security risk as this opens access to the full power of CamelContext API. | false | boolean |
| **allowTemplateFromHeader** (producer) | Whether the producer reads the CamelJteResourceUri, CamelJteTemplate and CamelJteDataModel headers. If false, the producer ignores all three headers. jte compiles a template to Java code, so a template from the CamelJteTemplate header can run any Java code in the JVM, and the CamelJteResourceUri header can name any resource, such as a file, an http URL or a bean. Enable it only when the route sets these headers, not a message sender. | false | boolean |
| **contentCache** (producer) | Sets whether to use resource content cache or not. | true | boolean |
| **contentType** (producer) | 
The jte ContentType of all the templates of the component. Plain writes the output of the template expressions as it is. Html makes the TemplateEngine check the HTML of the templates when it compiles them, and escape the output of each template expression for the HTML context it is in, such as element text or an attribute value. With preCompile=true, use the ContentType that the templates were precompiled with.

Enum values:

-   Plain
    
-   Html
    





 | Plain | ContentType |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **preCompile** (producer) | Whether the jte TemplateEngine uses templates that were precompiled at build time, such as with the jte Maven or Gradle plugin, instead of compiling each template the first time it is used. The precompiled classes (package gg.jte.generated.precompiled) are loaded from the workDir directory or the classpath of the application. In this mode the template sources are not read: the endpoint resourceUri is only the name of the template, and the CamelJteTemplate header is ignored. | false | boolean |
| **workDir** (producer) | The directory where the jte TemplateEngine writes the Java source and class files of the templates it compiles, or, with preCompile=true, the directory it loads the precompiled template classes from. A relative path is resolved against the working directory of the JVM. With preCompile=false, the component deletes the compiled templates in this directory (the gg/jte/generated/ondemand subdirectory) when it starts and when it shuts down. | jte-classes | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The JTE endpoint is configured using URI syntax:

jte:resourceUri

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **resourceUri** (producer) | **Required** Path to the resource. You can prefix with: classpath, file, http, ref, or bean. classpath, file and http load the resource using these protocols (classpath is default). ref will lookup the resource in the registry. bean will call a method on a bean to be used as the resource. For bean you can specify the method name after dot, eg bean:myBean.myMethod. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowContextMapAll** (producer) | Sets whether the context map should allow access to all details. By default only the message body and headers can be accessed. This option can be enabled for full access to the current Exchange and CamelContext. Doing so imposes a potential security risk as this opens access to the full power of CamelContext API. | false | boolean |
| **allowTemplateFromHeader** (producer) | Whether the producer reads the CamelJteResourceUri, CamelJteTemplate and CamelJteDataModel headers. If false, the producer ignores all three headers. jte compiles a template to Java code, so a template from the CamelJteTemplate header can run any Java code in the JVM, and the CamelJteResourceUri header can name any resource, such as a file, an http URL or a bean. Enable it only when the route sets these headers, not a message sender. | false | boolean |
| **contentCache** (producer) | Sets whether to use resource content cache or not. | true | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Headers

The JTE component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelJteResourceUri** (producer) Constant: [`JTE_RESOURCE_URI`](https://javadoc.io/doc/org.apache.camel/camel-jte/latest/org/apache/camel/component/jte/JteConstants.html#JTE_RESOURCE_URI) | The URI of the template to use instead of the resourceUri of the endpoint, with the same syntax as resourceUri. The producer removes the header and renders the message with the endpoint for this URI. Only read when allowTemplateFromHeader=true. |  | String |
| **CamelJteTemplate** (producer) Constant: [`JTE_TEMPLATE`](https://javadoc.io/doc/org.apache.camel/camel-jte/latest/org/apache/camel/component/jte/JteConstants.html#JTE_TEMPLATE) | The text of a jte template to render instead of the template of the endpoint. The producer removes the header. Each distinct template text is compiled once and kept until the component stops. Only read when allowTemplateFromHeader=true, and ignored when preCompile=true. |  | String |
| **CamelJteDataModel** (producer) Constant: [`JTE_DATA_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-jte/latest/org/apache/camel/component/jte/JteConstants.html#JTE_DATA_MODEL) | The object to pass to the template as its parameter, instead of the org.apache.camel.component.jte.Model that the producer builds from the message. Only read when allowTemplateFromHeader=true. |  | Object |

## Message Body

The message body at each side of the JTE component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The template takes an org.apache.camel.component.jte.Model: the body as it is in model.body, and converted to text by model.strBody(). With allowTemplateFromHeader=true the CamelJteDataModel header replaces the model. |
| **Producer output** | `text` (`java.lang.String`) | The text the template writes, with leading and trailing whitespace trimmed. The headers are kept. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### JTE Context

Camel will provide exchange information in the JTE context, as a `org.apache.camel.component.jte.Model` class with the following information:

 
| key | value |
| --- | --- |
| `exchange` | The `Exchange` itself (only if allowContextMapAll=true). |
| `headers` | The headers of the message as `java.util.Map`. |
| `body` | The message body as `Object`. |
| `strBody()` | The message body converted to a String |
| `header("key")` | Message header with the given key converted to a String value. |
| `exchangeProperty("key")` | Exchange property with the given key converted to a String value (only if allowContextMapAll=true). |

With `allowTemplateFromHeader=true`, you can set up your custom JTE data model in the message header with the key "**CamelJteDataModel**". The template then takes this object as its parameter instead of the `Model`.

### Dynamic templates

Camel provides two headers by which you can define a different resource location for a template or the template content itself. If any of these headers is set, and the endpoint has `allowTemplateFromHeader=true`, then Camel uses this over the endpoint configured resource. This allows you to provide a dynamic template at runtime.

Each distinct template text from the `CamelJteTemplate` header is compiled once, and the compiled template is kept until the component stops. So the templates in this header should come from a small, known set.

### Reloading templates

The component compiles a template the first time an endpoint renders it, and keeps the compiled template. With `contentCache=false` on the endpoint, the endpoint loads its template again for each message, and the template is compiled again when it has changed. Templates that the template includes (such as `@template.layout.page()`) are not loaded again.

With `preCompile=true`, the templates are precompiled, so `contentCache` has no effect, and the `resourceUri` must be the name of a precompiled template, without a scheme such as `classpath:` or `ref:`.

## Examples

For example, you could use something like:

-   Java
    
-   XML
    
-   YAML
    

```java
from("rest:get:item/{id}")
    .to("jte:com/acme/response.jte");
```

```xml
<route>
  <from uri="rest:get:item/{id}"/>
  <to uri="jte:com/acme/response.jte"/>
</route>
```

```yaml
- route:
    from:
      uri: rest:get:item/{id}
      steps:
        - to:
            uri: jte:com/acme/response.jte
```

To use a JTE template to formulate a response to the REST get call:

_Java-only: example JTE template file content_

```java
@import org.apache.camel.component.jte.Model
@param Model model

The item ${model.header("id")} is being processed.
```