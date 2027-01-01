# Schematron

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Schematron](http://www.schematron.com/index.html) is an XML-based language for validating XML instance documents. It is used to make assertions about data in an XML document, and it is also used to express operational and business rules. Schematron is an [ISO Standard](http://standards.iso.org/ittf/PubliclyAvailableStandards/index.html). The schematron component uses the leading [implementation](http://www.schematron.com/implementation.html) of ISO schematron. It is an XSLT based implementation. The schematron rules are run through [three XSLT pipelines](http://www.schematron.com/implementation.html), which generates a final XSLT which will be used as the basis for running the assertion against the XML document. The component is written in a way that Schematron rules are loaded at the start of the endpoint (only once) this is to minimize the overhead of instantiating a Java Templates object representing the rules.

-   **Category**: Validation
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.15
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/schematron.md), [Quarkus](../../camel-quarkus/next/reference/extensions/schematron.md) (JVM only)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-schematron</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-schematron-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-schematron</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-schematron` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
schematron://path?[options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (5) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Message body

The message body is the XML document to validate. A message without a body fails with an `InvalidPayloadException`.

The body can be a `String`, a `javax.xml.transform.Source`, or bytes such as a `byte[]`, an `InputStream` or a file. The parser reads bytes using the encoding of the XML declaration (or UTF-8 when there is none), unless the exchange has a charset set (the `CamelCharsetName` exchange property), in which case the body is decoded with that charset. A `String` is already decoded, so the encoding in its XML declaration is ignored.

## Examples

### URI and path syntax

The following example shows how to invoke the schematron processor. The schematron rules file is sourced from the class path:

**Java**

```java
from("direct:start").to("schematron://sch/schematron.sch").to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="schematron://sch/schematron.sch"/>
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
            uri: schematron://sch/schematron.sch
        - to:
            uri: mock:result
```

The following example shows a more advanced route with validation and error handling. The schematron rules file is sourced from the file system:

**Java**

```java
from("direct:start")
    .to("schematron:///usr/local/sch/schematron.sch")
    .log("Schematron validation status: ${in.header.CamelSchematronValidationStatus}")
    .choice()
        .when(simple("${in.header.CamelSchematronValidationStatus} == 'SUCCESS'"))
            .to("mock:success")
        .otherwise()
            .log("Failed schematron validation")
            .setBody(header("CamelSchematronValidationReport"))
            .to("mock:failure");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="schematron:///usr/local/sch/schematron.sch"/>
  <log message="Schematron validation status: ${in.header.CamelSchematronValidationStatus}"/>
  <choice>
    <when>
      <simple>${in.header.CamelSchematronValidationStatus} == 'SUCCESS'</simple>
      <to uri="mock:success"/>
    </when>
    <otherwise>
      <log message="Failed schematron validation"/>
      <setBody>
        <header>CamelSchematronValidationReport</header>
      </setBody>
      <to uri="mock:failure"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: schematron:///usr/local/sch/schematron.sch
        - log:
            message: "Schematron validation status: ${in.header.CamelSchematronValidationStatus}"
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${in.header.CamelSchematronValidationStatus} == 'SUCCESS'"
                steps:
                  - to:
                      uri: mock:success
            otherwise:
              steps:
                - log:
                    message: Failed schematron validation
                - setBody:
                    expression:
                      header:
                        expression: CamelSchematronValidationReport
                - to:
                    uri: mock:failure
```

> **Tip**
> **Where to store schematron rules?**
>
> Schematron rules can change with business requirement, as such it is recommended to store these rules somewhere in a file system. When the schematron component endpoint is started, the rules are compiled into XSLT as a Java Templates Object. This is done only once to minimize the overhead of instantiating Java Templates object, which can be an expensive operation for a large set of rules and given that the process goes through three pipelines of [XSLT transformations](http://www.schematron.com/implementation.html). So if you happen to store the rules in the file system, in the event of an update, the endpoint must be started again to compile the changed rules, for example by restarting the CamelContext. Restarting a route is not enough, as the endpoints of a route keep running when the route stops. No harm in storing these rules in the class path though, but you will have to build and deploy the component to pick up the changes.

### Rules that include other rules

The component does not load the files that the rules include with `sch:include` by itself. The XSLT transformer that compiles the rules is hardened, and refuses to load external stylesheets (`ACCESS_EXTERNAL_STYLESHEET` is empty), so an include of another file fails unless you resolve it.

To use `sch:include`, set the `uriResolver` option to a custom `javax.xml.transform.URIResolver` bean. The component calls it for every URI that is not one of the ISO Schematron stylesheets it ships, with the `href` of the include and the location of the rules (a classpath URL or a file URI) as the `base` URI.

The following resolver loads the included files from the classpath folder of the rules:

```java
public class ClasspathIncludeResolver implements URIResolver {

    private final String folder;

    public ClasspathIncludeResolver(String folder) {
        this.folder = folder;
    }

    @Override
    public Source resolve(String href, String base) throws TransformerException {
        String name = folder + "/" + href;
        URL url = ClasspathIncludeResolver.class.getClassLoader().getResource(name);
        if (url == null) {
            throw new TransformerException("Included rules not found on the classpath: " + name);
        }
        try {
            return new StreamSource(url.openStream(), url.toExternalForm());
        } catch (IOException e) {
            throw new TransformerException(e);
        }
    }
}
```

Bind it in the registry, and refer to it in the endpoint:

```java
context.getRegistry().bind("includeResolver", new ClasspathIncludeResolver("sch"));

from("direct:start")
    .to("schematron:sch/rules-with-include.sch?uriResolver=#includeResolver")
    .to("mock:result");
```

When the rules are on the file system, you can instead resolve the `href` against the `base` URI, for example with `URI.create(base).resolve(href)`, and return a `StreamSource` for the result.

### Schematron rules and report examples

Here is an example of schematron rules

```xml
<?xml version="1.0" encoding="UTF-8"?>
<schema xmlns="http://purl.oclc.org/dsdl/schematron">
   <title>Check Sections 12/07</title>
   <pattern id="section-check">
      <rule context="section">
         <assert test="title">This section has no title</assert>
         <assert test="para">This section has no paragraphs</assert>
      </rule>
   </pattern>
</schema>
```

Here is an example of schematron report:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<svrl:schematron-output xmlns:svrl="http://purl.oclc.org/dsdl/svrl"
 xmlns:iso="http://purl.oclc.org/dsdl/schematron"
 xmlns:saxon="http://saxon.sf.net/"
 xmlns:schold="http://www.ascc.net/xml/schematron"
 xmlns:xhtml="http://www.w3.org/1999/xhtml"
 xmlns:xs="http://www.w3.org/2001/XMLSchema"
 xmlns:xsd="http://www.w3.org/2001/XMLSchema" schemaVersion="" title="">

   <svrl:active-pattern document="" />
   <svrl:fired-rule context="chapter" />
   <svrl:failed-assert test="title" location="/doc[1]/chapter[1]">
      <svrl:text>A chapter should have a title</svrl:text>
   </svrl:failed-assert>
   <svrl:fired-rule context="chapter" />
   <svrl:failed-assert test="title" location="/doc[1]/chapter[2]">
      <svrl:text>A chapter should have a title</svrl:text>
   </svrl:failed-assert>
   <svrl:fired-rule context="chapter" />
</svrl:schematron-output>
```

> **Tip**
> **Useful Links and resources**
>
> -   [Introduction to Schematron](http://www.mulberrytech.com/papers/schematron-Philly.pdf) by Mulleberry technologies. An excellent document in PDF to get you started on Schematron.
>     
> -   [Schematron official site](http://www.schematron.com). This contains links to other resources

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Schematron endpoint is configured using URI syntax:

```
schematron:path
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **path** (producer) | **Required** The location of the Schematron rules file, which is compiled to XSLT once, when the endpoint starts. It is loaded from the classpath by default; use the file:, http: or ref: prefix for another location. When it cannot be loaded that way, it is read as a path in the file system. Not used when the rules option is set. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **abort** (producer) | Whether to throw a SchematronValidationException, which fails the exchange, when the SVRL report has a failed assert (svrl:failed-assert). By default, the validation status and the report are set as headers and routing continues. The headers are also set when the exception is thrown. A successful report (svrl:successful-report) is not a failure. | false | boolean |
| **rules** (producer) | The compiled Schematron rules to use instead of loading the rules from the path: a javax.xml.transform.Templates of the XSLT stylesheet that the ISO Schematron pipeline produces from the rules, which must output an SVRL report. |  | Templates |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **uriResolver** (advanced) | A custom javax.xml.transform.URIResolver that resolves the files referenced by the rules, such as sch:include, when the rules are compiled. The component first looks up each URI among the ISO Schematron XSLT stylesheets it ships, and calls this resolver for the others, with the location of the rules as the base URI. Without this resolver, an sch:include of another file fails, as the hardened XSLT transformer refuses to load external files. |  | URIResolver |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.schematron.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Schematron component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelSchematronValidationStatus** (producer) Constant: [`VALIDATION_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-schematron/latest/org/apache/camel/component/schematron/SchematronConstants.html#VALIDATION_STATUS) | Set by the producer after it validated the body: FAILED when the report has a failed assertion (an svrl:failed-assert element), otherwise SUCCESS. When the abort option is true, a failed validation also throws a SchematronValidationException. |  | String |
| **CamelSchematronValidationReport** (producer) Constant: [`VALIDATION_REPORT`](https://javadoc.io/doc/org.apache.camel/camel-schematron/latest/org/apache/camel/component/schematron/SchematronConstants.html#VALIDATION_REPORT) | Set by the producer after it validated the body: the validation report, a Schematron Validation Report Language (SVRL) document as an XML String. |  | String |

## Message Body

The message body at each side of the Schematron component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `pojo`, as xml | The XML to validate: text, bytes, a stream, a file, a DOM or another javax.xml.transform.Source. A Map or another POJO is read as its toString(): marshal it first; no body fails. |
| **Producer output** | `unchanged` | Unchanged: the CamelSchematronValidationStatus header is SUCCESS or FAILED, and CamelSchematronValidationReport holds the SVRL report. With abort, a failed assert throws a SchematronValidationException. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).