# SAP NetWeaver

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The SAP Netweaver integrates with the [SAP NetWeaver Gateway](http://scn.sap.com/community/developer-center/netweaver-gateway) using HTTP transports.

This camel component supports only producer endpoints.

-   **Category**: SaaS
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.12
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/sap-netweaver.md), [Quarkus](../../camel-quarkus/next/reference/extensions/sap-netweaver.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-sap-netweaver</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-sap-netweaver-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-sap-netweaver</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-sap-netweaver` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

The URI scheme for a sap netweaver gateway component is as follows

```
sap-netweaver:https://host:8080/path?username=foo&password=secret
```

Jump to: [Endpoint Options](#_generated_endpoint) (7) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (3) | [Message Body](#_generated_body)

## Prerequisites

You would need to have an account on the SAP NetWeaver system to be able to leverage this component. SAP provides a [demo setup](http://scn.sap.com/docs/DOC-31221#section6) where you can request an account.

This component uses the basic authentication scheme for logging into SAP NetWeaver.

## Examples

This example is using the flight demo example from SAP, which is available online over the internet [here](http://scn.sap.com/docs/DOC-31221).

In the route below we request the SAP NetWeaver demo server using the following url

```
https://sapes4.sapdevcenter.com/sap/opu/odata/IWFND/RMTSAMPLEFLIGHT
```

And we want to execute the following command

```text
FlightCollection(carrid='AA',connid='0017',fldate=datetime'2016-04-20T00%3A00%3A00')
```

To get flight details for the given flight. The command syntax is in [MS ADO.Net Data Service](http://msdn.microsoft.com/en-us/library/cc956153.aspx) format.

We have the following Camel route

**Java**

```java
from("direct:start")
    .setHeader("CamelNetWeaverCommand", constant("FlightCollection(carrid='AA',connid='0017',fldate=datetime'2016-04-20T00%3A00%3A00')"))
    .to("sap-netweaver:https://sapes4.sapdevcenter.com/sap/opu/odata/IWFND/RMTSAMPLEFLIGHT?username=P1909969254&password=TODO")
    .to("log:response")
    .to("velocity:flight-info.vm");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelNetWeaverCommand">
    <constant>FlightCollection(carrid='AA',connid='0017',fldate=datetime'2016-04-20T00%3A00%3A00')</constant>
  </setHeader>
  <to uri="sap-netweaver:https://sapes4.sapdevcenter.com/sap/opu/odata/IWFND/RMTSAMPLEFLIGHT?username=P1909969254&amp;password=TODO"/>
  <to uri="log:response"/>
  <to uri="velocity:flight-info.vm"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelNetWeaverCommand
            expression:
              constant:
                expression: "FlightCollection(carrid='AA',connid='0017',fldate=datetime'2016-04-20T00%3A00%3A00')"
        - to:
            uri: sap-netweaver:https://sapes4.sapdevcenter.com/sap/opu/odata/IWFND/RMTSAMPLEFLIGHT
            parameters:
              username: P1909969254
              password: TODO
        - to:
            uri: log:response
        - to:
            uri: velocity:flight-info.vm
```

The password is invalid. You would need to create an account at SAP first to run the demo.

The velocity template is used for formatting the response to a basic HTML page

```xml
<html>
  <body>
  Flight information:

  <p/>
  <br/>Airline ID: $body["AirLineID"]
  <br/>Aircraft Type: $body["AirCraftType"]
  <br/>Departure city: $body["FlightDetails"]["DepartureCity"]
  <br/>Departure airport: $body["FlightDetails"]["DepartureAirPort"]
  <br/>Destination city: $body["FlightDetails"]["DestinationCity"]
  <br/>Destination airport: $body["FlightDetails"]["DestinationAirPort"]

  </body>
</html>
```

When running the application, you get sample output:

```
Flight information:
Airline ID: AA
Aircraft Type: 747-400
Departure city: new york
Departure airport: JFK
Destination city: SAN FRANCISCO
Destination airport: SFO
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The SAP NetWeaver endpoint is configured using URI syntax:

```
sap-netweaver:url
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **url** (producer) | **Required** The URL of the SAP NetWeaver Gateway OData service, such as [https://host:port/sap/opu/odata/IWFND/RMTSAMPLEFLIGHT](https://host:port/sap/opu/odata/IWFND/RMTSAMPLEFLIGHT). The URL is resolved as a Camel endpoint URI, so an http or https URL uses the camel-http component, and the OData command of the CamelNetWeaverCommand header is appended to its path. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **flatternMap** (producer) | Whether to set the value of the single entry as the message body, instead of the Map, when the JSON Map has only one entry (such as the d root of an OData V2 response). Only used when json and jsonAsMap are true. | true | boolean |
| **json** (producer) | Whether to ask the service for JSON, by sending the HTTP header Accept: application/json. When false, no Accept header is sent and the service returns its default format (Atom XML for an OData V2 service of SAP NetWeaver Gateway), which is set as text in the message body. | true | boolean |
| **jsonAsMap** (producer) | Whether to read the JSON response into a java.util.Map (with Jackson) and set it as the message body. When false, the JSON is set as text. Only used when json is true. | true | boolean |
| **password** (producer) | **Required** The password to log in to SAP NetWeaver Gateway with HTTP Basic authentication. |  | String |
| **username** (producer) | **Required** The user name to log in to SAP NetWeaver Gateway with HTTP Basic authentication. The credentials are sent when the server asks for them, and only to the host and port of the url. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.sap-netweaver.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The SAP NetWeaver component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelNetWeaverCommand** (producer) Constant: [`COMMAND`](https://javadoc.io/doc/org.apache.camel/camel-sap-netweaver/latest/org/apache/camel/component/sap/netweaver/NetWeaverConstants.html#COMMAND) | **Required** The OData command to read: a resource path relative to the url of the endpoint, such as FlightCollection(carrid='AA',connid='0017',fldate=datetime'2016-04-20T00%3A00%3A00'), optionally followed by a query string with OData system query options such as $filter or $top. The producer appends it to the url and sends an HTTP GET request; the message body is not sent. |  | String |
| **CamelHttpPath** (producer) Constant: [`HTTP_PATH`](https://javadoc.io/doc/org.apache.camel/camel-sap-netweaver/latest/org/apache/camel/component/sap/netweaver/NetWeaverConstants.html#HTTP_PATH) | Not read from the message: the producer sets this header on its own HTTP request to the value of the CamelNetWeaverCommand header, so that the command is appended to the path of the url. |  | String |
| **Accept** (producer) Constant: [`ACCEPT`](https://javadoc.io/doc/org.apache.camel/camel-sap-netweaver/latest/org/apache/camel/component/sap/netweaver/NetWeaverConstants.html#ACCEPT) | Not read from the message: the producer sets this HTTP header on its own HTTP request to application/json when the json option is true. |  | String |

## Message Body

The message body at each side of the SAP NetWeaver component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The body is not sent: the producer makes a GET of the OData command in the CamelNetWeaverCommand header. |
| **Producer output** | `map`, `list` or `null` | 
The JSON response read into a Map; when it has one entry, such as the d of OData, the value of that entry instead, a Map or a List. Null for a response without a body; a JSON array or a response that is not JSON fails. With jsonAsMap=false or json=false the response as text.

-   With `flatternMap=false`: `map` or `null`
    
-   With `jsonAsMap=false`: `text` or `null`
    
-   With `json=false`: `text` or `null`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).