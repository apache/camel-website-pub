# Message Size

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel can measure the size of the body and the headers of each message, for each endpoint. Use it to find which route gets or sends big messages, and to handle a big message in another way.

## See the sizes

With `camel run`, this is on. The command `camel get endpoint` shows the average for each endpoint:

```text
 DIR  TOTAL  SCOPE     BODY-SIZE  HDR-SIZE  URI
  in      2  internal       11 B       0 B  seda://orders
 out      2  remote         20 B      43 B  file://out?fileName=x.txt
```

`in` is a message that a route gets, and `out` is one that it sends. When a call has an answer, the bigger one of the two counts for `out`.

## Turn it on

With the `dev` [profile](profiles.md), such as with `camel run`, it is on. Otherwise, it needs **both** of these. With only the first one, nothing is measured:

**Application Properties**

```properties
camel.main.messageSizeEnabled = true
camel.main.jmxManagementStatisticsLevel = Extended
```

**Java**

```java
context.setMessageSize(true);
context.getManagementStrategy().getManagementAgent()
    .setStatisticsLevel(ManagementStatisticsLevel.Extended);
```

It is for all endpoints. It cannot be turned on for one route only.

## Use the size in a route

The size of the message that came in is in two exchange properties. This route sends messages of more than 1 MB another way:

**Java**

```java
from("seda:start")
    .log("Body size: ${exchangeProperty.CamelMessageBodySize} bytes")
    .choice()
        .when(exchangeProperty("CamelMessageBodySize").isGreaterThan(1048576))
            .to("direct:largeMessage")
        .otherwise()
            .to("direct:normalMessage");
```

**XML**

```xml
<route>
    <from uri="seda:start"/>
    <log message="Body size: ${exchangeProperty.CamelMessageBodySize} bytes"/>
    <choice>
        <when>
            <simple>${exchangeProperty.CamelMessageBodySize} > 1048576</simple>
            <to uri="direct:largeMessage"/>
        </when>
        <otherwise>
            <to uri="direct:normalMessage"/>
        </otherwise>
    </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:start
      steps:
        - log:
            message: "Body size: ${exchangeProperty.CamelMessageBodySize} bytes"
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${exchangeProperty.CamelMessageBodySize} > 1048576"
                steps:
                  - to:
                      uri: direct:largeMessage
            otherwise:
              steps:
                - to:
                    uri: direct:normalMessage
```

 
| Property | Description |
| --- | --- |
| `CamelMessageBodySize` | Body size in bytes, or -1 if unknown |
| `CamelMessageHeadersSize` | Total headers size in bytes |

They do not change when the route sets another body. When measuring is off, there are no such properties, and the condition above is false.

To only refuse big messages, the options of the component are simpler. See [Large Payloads](large-payloads.md).

## How the size is computed

 
| Body type | Size computation |
| --- | --- |
| null | 0 |
| byte\[\] | Array length |
| String | UTF-8 encoded byte length |
| StreamCache | `length()` method (-1 when it is 0) |
| WrappedFile | `getFileLength()` method (covers file, FTP, and similar components; -1 when it is 0) |
| File | `length()` method |
| Path | `Files.size()` |
| Collection | Estimate: the sum of the sizes of its elements |
| Map | Estimate: the sum of the sizes of its keys and values |
| Content-Length header | Fallback: uses the `Content-Length` message header value |
| Other | \-1 (unknown, not tracked) |

A message with an unknown size does not count in the average. A body that is a stream, such as an `InputStream`, has a known size only with [Stream Caching](stream-caching.md), which is on by default, or a `Content-Length` header.

The size of the headers is the length in bytes of all names and values as text.

## In JMX

The MBean `type=services,name=DefaultRuntimeEndpointRegistry` has the smallest, biggest and average size in the table `endpointStatistics`:

 
| Column | Description |
| --- | --- |
| url | Endpoint URI |
| routeId | Associated route ID |
| direction | `in` for consumer endpoints, `out` for producer endpoints |
| hits | Number of messages processed |
| minBodySize | Smallest message body size observed (bytes), -1 if not tracked |
| maxBodySize | Largest message body size observed (bytes), -1 if not tracked |
| meanBodySize | Average message body size observed (bytes), -1 if not tracked |
| minHeadersSize | Smallest total headers size observed (bytes), -1 if not tracked |
| maxHeadersSize | Largest total headers size observed (bytes), -1 if not tracked |
| meanHeadersSize | Average total headers size observed (bytes), -1 if not tracked |

They start again when the statistics of the endpoint registry are reset.

## Your own computation

For your own body types, implement `org.apache.camel.spi.MessageSizeStrategy`:

```java
context.setMessageSizeStrategy(new MyCustomMessageSizeStrategy());
context.setMessageSize(true);
```