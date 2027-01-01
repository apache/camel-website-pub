# Data Format

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Data Format component allows using [Data Format](../../manual/data-format.md) as a Camel Component.

-   **Category**: Core, Transformation
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.12
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/dataformat.md), [Quarkus](../../camel-quarkus/next/reference/extensions/dataformat.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-dataformat</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-dataformat-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-dataformat</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-dataformat` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
dataformat:name:(marshal|unmarshal)[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (3) | [Component Options](#_generated_component) (2) | [Message Body](#_generated_body)

Where **name** is the name of the Data Format. And then followed by the operation which must either be `marshal` or `unmarshal`. The options are used for configuring the [Data Format](../../manual/data-format.md) in use. See the Data Format documentation for which options it supports.

## DataFormat Options

## Examples

For example, to use the [JAXB](dataformats/jaxb-dataformat.md) [Data Format](../../manual/data-format.md), we can do as follows:

**Java**

```java
from("activemq:My.Queue").
  to("dataformat:jaxb:unmarshal?contextPath=com.acme.model").
  to("mqseries:Another.Queue");
```

**XML**

```xml
<route>
  <from uri="activemq:My.Queue"/>
  <to uri="dataformat:jaxb:unmarshal?contextPath=com.acme.model"/>
  <to uri="mqseries:Another.Queue"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:My.Queue
      steps:
        - to:
            uri: dataformat:jaxb:unmarshal
            parameters:
              contextPath: com.acme.model
        - to:
            uri: mqseries:Another.Queue
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Data Format endpoint is configured using URI syntax:

```
dataformat:name:operation
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (producer) | **Required** The name of the data format, for example jaxb, csv or jackson. The endpoint gets its own instance of the data format, configured first from the DataFormat bean of this name in the registry or the global camel.dataformat properties of this data format, and then from the other URI parameters of the endpoint. If no data format of this name can be created, the DataFormat bean of this name in the registry is used, and the URI parameters are set on that bean, which is shared with the other users of the bean. |  | String |
| **operation** (producer) | 
**Required** Whether the producer marshals the message body into the data format (marshal) or unmarshals the message body from the data format (unmarshal), as the marshal and unmarshal EIPs do.

Enum values:

-   marshal
    
-   unmarshal
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.dataformat.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the Data Format component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The body the data format named in the path takes, as for the marshal and unmarshal EIPs. |
| **Producer output** | `unknown` | The body the data format named in the path gives, as for the marshal and unmarshal EIPs. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).