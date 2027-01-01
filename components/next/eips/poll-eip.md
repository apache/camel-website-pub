# Poll

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Poll EIP fetches one message when the route needs it, such as a file from an FTP server or the next message of a queue. This message becomes the body.

## Example

When a message comes to `direct:payload`, the route downloads the report:

**Java**

```java
from("direct:payload")
    .poll("ftp:myserver.com/myfolder?fileName=report-file.pdf");
```

**XML**

```xml
<route>
    <from uri="direct:payload"/>
    <poll uri="ftp:myserver.com/myfolder?fileName=report-file.pdf"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:payload
      steps:
        - poll:
            uri: ftp:myserver.com/myfolder
            parameters:
              fileName: report-file.pdf
```

The body is the file now, and there are headers such as `CamelFileName`. After the route, the file on the server is moved to the folder `.camel`, as with every file that Camel reads. To leave it there, add `noop=true&idempotent=false`.

 
| Use | When |
| --- | --- |
| [Enrich](enrich-eip.md) | You ask another system and it answers, such as a web service, a database or another route |
| Poll | You fetch one message from a place, such as a file or a queue, and it replaces the body |
| [Poll Enrich](pollEnrich-eip.md) | The same, but you want to merge the message with the one that you have |
| [To](to-eip.md) | You ask another system, and the answer replaces the body, or goes into a variable |

To add a value that is in the message already, use [Set Body](setBody-eip.md) or [Set Header](setHeader-eip.md). See also [Message Translator](message-translator.md).

## When There Is No Message

 
| `timeout` | What happens when there is no message |
| --- | --- |
| 5000 | Camel waits up to 5 seconds, and then the body is `null` |
| 0 | Camel does not wait. The body is `null`. |
| \-1 | Camel waits until there is a message. This can be for ever. |

The default is 20 seconds.

A route should look at the body before it goes on:

**Java**

```java
from("direct:next")
    .poll("jms:queue:orders", 1000)
    .choice()
        .when(body().isNull())
            .log("There is no order")
        .otherwise()
            .to("direct:order");
```

**XML**

```xml
<route>
  <from uri="direct:next"/>
  <poll uri="jms:queue:orders" timeout="1000"/>
  <choice>
    <when>
      <simple>${body} == null</simple>
      <log message="There is no order"/>
    </when>
    <otherwise>
      <to uri="direct:order"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:next
      steps:
        - poll:
            uri: jms:queue:orders
            timeout: 1000
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body} == null"
                steps:
                  - log:
                      message: There is no order
            otherwise:
              steps:
                - to:
                    uri: direct:order
```

## A File Name from the Message

The URI can have [Simple](../languages/simple-language.md) expressions in it. Here, the header `id` says which report to download:

**Java**

```java
from("direct:payload")
    .poll("ftp:myserver.com/myfolder?fileName=report-${header.id}.pdf");
```

**XML**

```xml
<route>
    <from uri="direct:payload"/>
    <poll uri="ftp:myserver.com/myfolder?fileName=report-${header.id}.pdf"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:payload
      steps:
        - poll:
            uri: ftp:myserver.com/myfolder
            parameters:
              fileName: "report-${header.id}.pdf"
```

> **Warning**
> When the value comes from a client, check it first. Otherwise, somebody can ask for other files than the reports, such as with `../` in the name.

More about files is on the page of Poll Enrich, and is the same here: [file functions in the name](pollEnrich-eip.md#_the_file_name_of_a_dynamic_uri), [when the file is moved](pollEnrich-eip.md#_when_the_polled_file_is_moved_or_deleted), [which file comes first](pollEnrich-eip.md#_using_poll_enrich_with_file_based_components) and [reading all files of a folder](pollEnrich-eip.md#_read_all_the_files_of_a_folder).

## Example: Download a File with a Web Service

This web service, written with the [Rest DSL](../../../manual/rest-dsl.md), answers with a file from [AWS S3](../aws2-s3-component.md):

**Java**

```java
rest("/report")
    .get("/{id}/payload")
        .to("direct:payload");

from("direct:payload")
    .poll("aws2-s3:reports"
          + "?deleteAfterRead=false&fileName=report-file.pdf");
```

**XML**

```xml
<camel>
  <rest path="/report" description="Report REST API">
      <get path="/{id}/payload">
          <to uri="direct:payload"/>
      </get>
  </rest>
  <route>
      <from uri="direct:payload"/>
      <poll uri="aws2-s3:reports?deleteAfterRead=false&amp;fileName=report-file.pdf"/>
  </route>
</camel>
```

**YAML**

```yaml
- rest:
    path: /report
    get:
      - path: /{id}/payload
        to:
          uri: direct:payload
- route:
    from:
      uri: direct:payload
      steps:
        - poll:
            uri: aws2-s3:reports
            parameters:
              deleteAfterRead: false
              fileName: report-file.pdf
```

`deleteAfterRead=false` is important here. Without it, the file is deleted from the bucket after the first download.

## Options

The Poll eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **variableReceive** | To use a variable to store the received message body (only body, not headers). This makes it handy to use variables for user data and to easily control what data to use for sending and receiving. The received body is stored only in this variable, and not on the current message. |  | String |
| **uri** | **Required** The uri of the endpoint to poll a single message from. The result is stored in the original message body (or in a variable if variableReceive is set). |  | String |
| **timeout** | Timeout in millis when polling from the external service. The default value is 20000 (20 seconds). | 20000 | String |

## Message Body

The message body at each side of the Poll EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what the consumer of its endpoint receives | 
The message the consumer of the endpoint receives, or null when none came before the timeout. With variableReceive it goes into the variable, and the body stays as it was.

-   With `variableReceive` set: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).