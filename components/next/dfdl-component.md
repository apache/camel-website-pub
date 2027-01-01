# DFDL

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The DFDL component allows you to transform the fixed format data such as EDI message from/to XML using [Data Format Description Language](https://ogf.org/ogf/doku.php/standards/dfdl/dfdl.html), also known as DFDL. DFDL schema is an XML schema annotated with DFDL elements and attributes.

While DFDL schema defines the XML representation of the data structure, it also defines how the conversion between the fixed format and XML is processed using DFDL annotations.

This component uses [Apache Daffodil](https://daffodil.apache.org/) as an underlying DFDL implementation.

-   **Category**: Transformation
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.11
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/dfdl.md), [Quarkus](../../camel-quarkus/next/reference/extensions/dfdl.md) (JVM only)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-dfdl</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-dfdl-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-dfdl</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-dfdl` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
dfdl:schemaUri[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (5) | [Component Options](#_generated_component) (2) | [Message Body](#_generated_body)

The URI format contains **schemaUri**, which can be the classpath-local URI of the DFDL schema file.

## DFDL Schemas

Many DFDL schemas are freely available at [DFDLSchemas on GitHub](https://github.com/DFDLSchemas) including:

-   [UN/EDIFACT](https://github.com/DFDLSchemas/EDIFACT) — models UN/EDIFACT interchanges (ISO 9735) including Supply Chain messages (ORDERS, INVOIC, DESADV, etc.)
    
-   [NACHA](https://github.com/DFDLSchemas/NACHA) — ACH payment transactions
    
-   [HL7](https://github.com/DFDLSchemas/HL7-v2.7) — healthcare messaging
    
-   [PCAP](https://github.com/DFDLSchemas/PCAP) — network packet capture
    

## Using DFDL endpoints

The following format is an example of using DFDL to convert an EDI message to an XML using `X12-837P-dfdl.xsd` DFDL schema file.

**Java**

```java
from("direct:parse")
    .to("dfdl:X12-837P.dfdl.xsd");
```

**XML**

```xml
<route>
  <from uri="direct:parse"/>
  <to uri="dfdl:X12-837P.dfdl.xsd"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:parse
      steps:
        - to:
            uri: dfdl:X12-837P.dfdl.xsd
```

The following format is an example of using DFDL to convert an XML to an EDI message using `X12-837P-dfdl.xsd` DFDL schema file. Note that `UNPARSE` is specified for the `parseDirection` parameter.

**Java**

```java
from("direct:unparse")
    .to("dfdl:X12-837P.dfdl.xsd?parseDirection=UNPARSE");
```

**XML**

```xml
<route>
  <from uri="direct:unparse"/>
  <to uri="dfdl:X12-837P.dfdl.xsd?parseDirection=UNPARSE"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:unparse
      steps:
        - to:
            uri: dfdl:X12-837P.dfdl.xsd
            parameters:
              parseDirection: UNPARSE
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The DFDL endpoint is configured using URI syntax:

```
dfdl:schemaUri
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **schemaUri** (producer) | **Required** The location of the DFDL schema (an XML Schema with DFDL annotations), loaded from the classpath by default (with the file system as fallback), or from the file system with the file: prefix. Apache Daffodil compiles the schema once, when the endpoint starts, and a schema error fails the start. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **parseDirection** (producer) | 
Whether to parse or unparse the message body. PARSE reads the body as bytes of the data the DFDL schema describes and sets the body to the XML infoset as a DOM Document. UNPARSE reads the body as the XML infoset, converted to a DOM Document, and sets the body to the data as a ByteArrayOutputStream. A diagnostic error fails the exchange with a DfdlParseException or DfdlUnparseException that holds the Daffodil diagnostics.

Enum values:

-   PARSE
    
-   UNPARSE
    





 | PARSE | ParseDirection |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **rootElement** (advanced) | The name of the global element of the DFDL schema to use as the root of the infoset. When not set, Apache Daffodil uses the first global element declaration of the schema. |  | String |
| **rootNamespace** (advanced) | The namespace of the root element set by rootElement. When not set, Apache Daffodil infers the namespace from the schema, which works when only one global element has that name (in a namespace or in no namespace). It is used only when rootElement is set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.dfdl.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the DFDL component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | 
Data in the format the DFDL schema describes, such as an EDI message, to parse. UNPARSE takes the XML infoset as text, bytes, a stream, a file or a DOM Document. A Map or no body fails.

-   With `parseDirection=UNPARSE`: `text`, `bytes`, `stream`, `file` or `pojo`
    





 |
| **Producer output** | `pojo` (`org.w3c.dom.Document`) | 

The XML infoset as a DOM Document. UNPARSE gives the data in the format the DFDL schema describes as bytes, in a ByteArrayOutputStream.

-   With `parseDirection=UNPARSE`: `bytes` (`java.io.ByteArrayOutputStream`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).