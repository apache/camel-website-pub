# SAP NetWeaver

**Since Camel 2.12**

**Only producer is supported**

The SAP Netweaver integrates with the [SAP NetWeaver Gateway](http://scn.sap.com/community/developer-center/netweaver-gateway) using HTTP transports.

This camel component supports only producer endpoints.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-sap-netweaver</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

The URI scheme for a sap netweaver gateway component is as follows

sap-netweaver:https://host:8080/path?username=foo&password=secret

## Prerequisites

You would need to have an account on the SAP NetWeaver system to be able to leverage this component. SAP provides a [demo setup](http://scn.sap.com/docs/DOC-31221#section6) where you can request an account.

This component uses the basic authentication scheme for logging into SAP NetWeaver.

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

The SAP NetWeaver component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The SAP NetWeaver endpoint is configured using URI syntax:

sap-netweaver:url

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

## Examples

This example is using the flight demo example from SAP, which is available online over the internet [here](http://scn.sap.com/docs/DOC-31221).

In the route below we request the SAP NetWeaver demo server using the following url

https://sapes4.sapdevcenter.com/sap/opu/odata/IWFND/RMTSAMPLEFLIGHT

And we want to execute the following command

```text
FlightCollection(carrid='AA',connid='0017',fldate=datetime'2016-04-20T00%3A00%3A00')
```

To get flight details for the given flight. The command syntax is in [MS ADO.Net Data Service](http://msdn.microsoft.com/en-us/library/cc956153.aspx) format.

We have the following Camel route

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .setHeader("CamelNetWeaverCommand", constant("FlightCollection(carrid='AA',connid='0017',fldate=datetime'2016-04-20T00%3A00%3A00')"))
    .to("sap-netweaver:https://sapes4.sapdevcenter.com/sap/opu/odata/IWFND/RMTSAMPLEFLIGHT?username=P1909969254&password=TODO")
    .to("log:response")
    .to("velocity:flight-info.vm");
```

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

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelNetWeaverCommand
            constant: "FlightCollection(carrid='AA',connid='0017',fldate=datetime'2016-04-20T00%3A00%3A00')"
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

Flight information:
Airline ID: AA
Aircraft Type: 747-400
Departure city: new york
Departure airport: JFK
Destination city: SAN FRANCISCO
Destination airport: SFO