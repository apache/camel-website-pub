# Language

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Language component allows you to send `Exchange` to an endpoint which executes a script by any of the supported Languages in Camel.

By having a component to execute language scripts, it allows more dynamic routing capabilities. For example, by using the Routing Slip or [Dynamic Router](eips/dynamicRouter-eip.md) EIPs you can send messages to `language` endpoints where the script is dynamically defined as well.

You only have to include additional Camel components if the language of choice mandates it, such as using [Groovy](languages/groovy-language.md) or [JavaScript](languages/js-language.md) languages.

-   **Category**: Core, Script
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.5
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/language.md), [Quarkus](../../camel-quarkus/next/reference/extensions/language.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-language</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-language-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-language</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-language` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
language://languageName[:script][?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (11) | [Component Options](#_generated_component) (4) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

You can refer to an external resource for the script using the same notation as supported by the other [Language](#)s in Camel

```
language://languageName:resource:scheme:location][?options]
```

## Examples

For example, you can use the [Simple](languages/simple-language.md) language as [Message Translator](eips/message-translator.md) EIP:

**Java**

```java
from("direct:hello")
    .to("language:simple:Hello ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:hello"/>
  <to uri="language:simple:Hello ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:hello
      steps:
        - to:
            uri: "language:simple:Hello ${body}"
```

In case you want to convert the message body type, you can do this as well. However, it is better to use [Convert Body To](eips/convertBodyTo-eip.md):

**Java**

```java
from("direct:toString")
    .to("language:simple:${bodyAs(String.class)}");
```

**XML**

```xml
<route>
  <from uri="direct:toString"/>
  <to uri="language:simple:${bodyAs(String.class)}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:toString
      steps:
        - to:
            uri: "language:simple:${bodyAs(String.class)}"
```

You can also use the [Groovy](languages/groovy-language.md) language, such as this example where the input message will be multiplied with 2:

**Java**

```java
from("direct:double")
    .to("language:groovy:body * 2");
```

**XML**

```xml
<route>
  <from uri="direct:double"/>
  <to uri="language:groovy:body * 2"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:double
      steps:
        - to:
            uri: "language:groovy:body * 2"
```

You can also provide the script as a header as shown below, when the endpoint has `allowTemplateFromHeader=true`. Here we use [XPath](languages/xpath-language.md) language to extract the text from the `<foo>` tag.

_Java-only: providing the script as a message header_

```java
Object out = producer.requestBodyAndHeader("language:xpath?allowTemplateFromHeader=true", "<foo>Hello World</foo>", Exchange.LANGUAGE_SCRIPT, "/foo/text()");
assertEquals("Hello World", out);
```

A script from the header is used for that message only: it is never cached as the script of the endpoint, also with `cacheScript=true`, and the header is removed after use, so a later language endpoint runs its own script.

## Loading scripts from resources

You can specify a resource uri for a script to load in either the endpoint uri, or in the `Exchange.LANGUAGE_SCRIPT` header (with `allowTemplateFromHeader=true`). The uri must start with one of the following schemes: `file:`, `classpath:`, `http:`, `https:`, `ref:` or `bean:`

**Java**

```java
from("direct:start")
    .to("language:simple:resource:classpath:org/apache/camel/component/language/mysimplescript.txt")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="language:simple:resource:classpath:org/apache/camel/component/language/mysimplescript.txt"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: language:simple:resource:classpath:org/apache/camel/component/language/mysimplescript.txt
        - to:
            uri: mock:result
```

When the resource is given with the `resource:` prefix (see below), its content is by default loaded once and cached. However, you can disable the `contentCache` option and have the script loaded on each evaluation. For example, if the file `myscript.txt` is changed on disk, then the updated script is used:

**Java**

```java
from("direct:start")
    .to("language:simple:resource:file:myscript.txt?contentCache=false")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="language:simple:resource:file:myscript.txt?contentCache=false"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: language:simple:resource:file:myscript.txt
            parameters:
              contentCache: false
        - to:
            uri: mock:result
```

You can also refer to the script as a resource similar to how all the other [Language](#)s in Camel functions, by prefixing with `resource:` as shown below:

**Java**

```java
from("direct:start")
    .to("language:constant:resource:classpath:org/apache/camel/component/language/hello.txt")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="language:constant:resource:classpath:org/apache/camel/component/language/hello.txt"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: language:constant:resource:classpath:org/apache/camel/component/language/hello.txt
        - to:
            uri: mock:result
```

### Binary content

With `binary=true`, the content of the resource is not evaluated as a script, but is the result as a stream (`java.io.InputStream`). This works with and without the `resource:` prefix, for example to return an image:

**Java**

```java
from("direct:start")
    .to("language:constant:classpath:images/logo.png?binary=true")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="language:constant:classpath:images/logo.png?binary=true"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: language:constant:classpath:images/logo.png
            parameters:
              binary: true
        - to:
            uri: mock:result
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Language endpoint is configured using URI syntax:

```
language:languageName:resourceUri
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **languageName** (producer) | 
**Required** The name of the language that evaluates the script, such as simple, groovy, jsonpath or xpath. The language is resolved by this name when the endpoint is created, so the JAR of the language (for example camel-groovy) must be on the classpath.

Enum values:

-   bean
    
-   constant
    
-   datasonnet
    
-   exchangeProperty
    
-   file
    
-   groovy
    
-   header
    
-   hl7terser
    
-   java
    
-   jq
    
-   js
    
-   jsonpath
    
-   mvel
    
-   python
    
-   python3
    
-   quickjs
    
-   ref
    
-   simple
    
-   spel
    
-   tokenize
    
-   variable
    
-   xpath
    
-   xquery
    
-   xtokenize
    





 |  | String |
| **resourceUri** (producer) | The script, given in the URI after the language name, which is URL decoded as UTF-8. With the resource: prefix it is instead the URI of a resource that holds the script, for example resource:classpath:script.txt or resource:file:script.txt (a resource without a scheme is loaded from the classpath). The content of such a resource is read once and kept in memory when contentCache is enabled, and the script option takes precedence over it. Without the prefix, a script that starts with classpath:, file:, http:, https:, ref: or bean: is loaded from that resource, and #name looks it up in the Registry, on every message unless cacheScript is enabled. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowContextMapAll** (producer) | Sets whether the context map should allow access to all details. By default only the message body and headers can be accessed. This option can be enabled for full access to the current Exchange and CamelContext. Doing so imposes a potential security risk as this opens access to the full power of CamelContext API. | false | boolean |
| **allowTemplateFromHeader** (producer) | Whether the script can be given in the CamelLanguageScript message header. The header, when present, takes precedence over the script of the endpoint, is used for that message only, and is removed after use. It holds an org.apache.camel.Expression or the script text; text that starts with resource:, classpath:, file:, http:, https:, ref: or bean: is loaded from that resource, and #name looks it up in the Registry. Enable this only when the header cannot come from an untrusted sender, as the sender can then run any script of the language and load any resource. | false | boolean |
| **contentCache** (producer) | Sets whether to use resource content cache or not. | true | boolean |
| **resultType** (producer) | The fully qualified class name of the type of the result, such as java.lang.String. The language is given this type when it compiles the script, and the result is converted to it. Binary content is not converted. |  | String |
| **script** (producer) | The script to evaluate, as an alternative to giving it in the URI after the language name. It takes precedence over a resource given with the resource: prefix. A script that starts with classpath:, file:, http:, https:, ref: or bean: is loaded from that resource, and #name looks it up in the Registry, on every message unless cacheScript is enabled. |  | String |
| **transform** (producer) | Whether the result of the script replaces the message body. When false, the script is still evaluated, but its result is discarded and the message body is unchanged. | true | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **binary** (advanced) | Whether the content of the resource is binary data instead of a script. When true, the content is not evaluated, and the result is the content as a java.io.InputStream. Applies only when the script is loaded from a resource (with the resource: prefix, a scheme such as classpath: or file:, or #name). An inline script, or a script in the CamelLanguageScript header, is evaluated as usual. | false | boolean |
| **cacheScript** (advanced) | Whether to compile the script once and reuse the compiled expression for every message, instead of compiling it for each message. An inline script, or a script loaded from classpath:, file:, http:, https:, ref: or bean: (which is then loaded only once), is compiled before the first message. A script from a resource with the resource: prefix is compiled at the first message, and is kept only while contentCache is enabled. Reusing the expression can carry state of the language from one exchange to the next. A script in the CamelLanguageScript header is never cached. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.language.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowTemplateFromHeader** (producer) | The default of the allowTemplateFromHeader option of the endpoints: whether the script can be given in the CamelLanguageScript message header, which then takes precedence over the script of the endpoint. Enable this only when the header cannot come from an untrusted sender, as the sender can then run any script of the language and load any resource. | false | boolean |
| **contentCache** (producer) | The default of the contentCache option of the endpoints: whether the content of a resource given with the resource: prefix is read once and kept in memory, instead of being read for every message. | true | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Language component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelLanguageScript** (producer) Constant: [`LANGUAGE_SCRIPT`](https://javadoc.io/doc/org.apache.camel/camel-language/latest/org/apache/camel/component/language/LanguageConstants.html#LANGUAGE_SCRIPT) | The script to evaluate for this message, as the script text or an org.apache.camel.Expression. Read only when allowTemplateFromHeader is enabled. It takes precedence over the script of the endpoint, is never cached as the script of the endpoint (also with cacheScript=true), and the header is removed after use. Text that starts with resource:, classpath:, file:, http:, https:, ref: or bean: is loaded from that resource, and #name looks it up in the Registry. |  | Expression |

## Message Body

The message body at each side of the Language component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The body as the language of the script reads it. The script is in the uri, the script option or a resource, or in the CamelLanguageScript header with allowTemplateFromHeader=true, and never in the body. |
| **Producer output** | `unknown` | The result of the script, as the language gives it. Unchanged with transform=false. With binary=true the content of the resource as a stream, which is not evaluated.
With `resultType` set: an object of the class it names, or null.

-   With `transform=false`: `unchanged`
    
-   With `binary=true`: `stream`
    

Not known when `transform` or `binary` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).