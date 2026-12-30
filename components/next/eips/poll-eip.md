# Poll

Camel supports the [Content Enricher](http://www.enterpriseintegrationpatterns.com/DataEnricher.html) from the [EIP patterns](enterprise-integration-patterns.md).

![An enricher receives a basic message, gets the missing data from a resource, and sends on the enriched message](_images/eip/DataEnricher.gif)

In Camel the Content Enricher can be done in several ways:

-   Using [Enrich](enrich-eip.md) EIP, [Poll Enrich](pollEnrich-eip.md), or [Poll](#) EIP
    
-   Using a [Message Translator](message-translator.md)
    
-   Using a [Processor](../../../manual/processor.md) with the enrichment programmed in Java
    
-   Using a [Bean](bean-eip.md) EIP with the enrichment programmed in Java
    

The Poll EIP is a simplified [Poll Enrich](pollEnrich-eip.md) which only supports:

-   Static Endpoints
    
-   No custom aggregation or other advanced features
    
-   Uses a 20 seconds timeout (default)
    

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

## Polling a message using Poll EIP

`poll` uses a [Polling Consumer](polling-consumer.md) to obtain the data. It is usually used for [Event Message](event-message.md) messaging, for instance, to read a file or download a file using FTP.

We have three methods when polling:

-   `receive`: Waits until a message is available and then returns it. **Warning** that this method could block indefinitely if no messages are available.
    
-   `receiveNoWait`: Attempts to receive a message exchange immediately without waiting and returning `null` if a message exchange is not available yet.
    
-   `receive(timeout)`: Attempts to receive a message exchange, waiting up to the given timeout to expire if a message is not yet available. Returns the message or `null` if the timeout expired.
    

### Timeout

By default, Camel will use the `receive(timeout)` which has a 20 seconds timeout.

You can pass in a timeout value that determines which method to use:

-   if timeout is `-1` or other negative number then `receive` is selected (**Important:** the `receive` method may block if there is no message)
    
-   if timeout is `0` then `receiveNoWait` is selected
    
-   otherwise, `receive(timeout)` is selected
    

The timeout values are in milliseconds.

### Using Poll

For example to download an FTP file:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:payload")
  .poll("ftp:myserver.com/myfolder?fileName=report-file.pdf");
```

```xml
<route>
    <from uri="direct:payload"/>
    <poll uri="ftp:myserver.com/myfolder?fileName=report-file.pdf"/>
</route>
```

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

> **Note**
> You can use dynamic values using the simple language in the uri, as shown below:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:payload")
  .poll("ftp:myserver.com/myfolder?fileName=report-${header.id}.pdf");
```

```xml
<route>
    <from uri="direct:payload"/>
    <poll uri="ftp:myserver.com/myfolder?fileName=report-${header.id}.pdf"/>
</route>
```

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

### Using Poll with Rest DSL

You can also use `poll` with [Rest DSL](../../../manual/rest-dsl.md) to, for example, download a file from [AWS S3](../aws2-s3-component.md) as the response of an API call.

-   Java
    
-   XML
    
-   YAML
    

```java
rest("/report")
  .get("/{id}/payload")
    .to("direct:payload");

from("direct:payload")
  .poll("aws2-s3:xavier-dev?amazonS3Client=#s3client&deleteAfterRead=false&fileName=report-file.pdf");
```

```xml
<rest path="/report" description="Report REST API">
    <get path="/{id}/payload">
        <to uri="direct:payload"/>
    </get>
</rest>

<route>
    <from uri="direct:payload"/>
    <poll uri="aws2-s3:xavier-dev?amazonS3Client=#s3client&amp;deleteAfterRead=false&amp;fileName=report-file.pdf"/>
</route>
```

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
            uri: aws2-s3:xavier-dev
            parameters:
              amazonS3Client: "#s3client"
              deleteAfterRead: false
              fileName: report-file.pdf
```

### Using Poll with file based components

When using `poll` or `pollEnrich` with the file based components, then the `eagerMaxMessagesPerPoll` option has changed default from `false` to `true` from **Camel 4.13** onwards. Only use-cases where you need to sort the files first, requires to explicit set the option `eagerMaxMessagesPerPoll=false` to make Camel scan for all files first before sorting, and then `poll` or `pollEnrich` will then pick the top file after the sorting.

This improves performance for use-cases without need for sorting first.

Each call of `poll` or `pollEnrich` returns one file. To read all the files of a directory, see [Reading all the files of a directory](pollEnrich-eip.md#_reading_all_the_files_of_a_directory).

#### The file name of a dynamic uri

With the file based components (file, ftp, ftps, sftp, smb and azure-files), Camel reuses one endpoint for every message, and the consumer evaluates the `fileName` option when it looks for the file:

-   A `fileName` that uses the file functions, such as `${file:onlyname.noext}` or `${date:file:yyyyMMdd}`, is evaluated for each file found, as these functions read that file.
    
-   Any other `fileName` is evaluated on the current message: its body, headers, variables and exchange properties.
    

For example, the body is the name of the report to download:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:report")
  .poll("ftp:myserver.com/myfolder?fileName=${body}");
```

```xml
<route>
    <from uri="direct:report"/>
    <poll uri="ftp:myserver.com/myfolder?fileName=${body}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:report
      steps:
        - poll:
            uri: ftp:myserver.com/myfolder
            parameters:
              fileName: "${body}"
```

> **Note**
> Before Camel 4.24, `${body}` in the `fileName` was the file found, not the current message, and only the headers, variables and exchange properties of the message could be used. With an older version, put the value in a header or a variable first.

To evaluate the whole uri on the message instead, with an endpoint for each file name, set `allowOptimisedComponents` to `false`.

## See More

-   [Poll EIP](#)
    
-   [Enrich EIP](enrich-eip.md)