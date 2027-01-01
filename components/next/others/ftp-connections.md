# FTP - Connections

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to FTP Component](../ftp-component.md)

What happens when the server is down or slow, and the options of the FTP client.

## When the Server Is Down

By default, a route that reads files hides the problem. Camel writes one `WARN`, and then counts each poll as one that found no files:

-   The health check stays green.
    
-   With `sendEmptyMessageWhenIdle=true`, your route gets an empty message.
    
-   `pollEnrich` gets `null`, as from an empty folder.
    

With `throwExceptionOnConnectFailed=true`, the poll fails. Then the health check goes red, and with `bridgeErrorHandler=true`, your route can handle the error. This route also waits longer after three failures:

**Java**

```java
onException(GenericFileOperationFailedException.class)
    .handled(true)
    .log(LoggingLevel.ERROR, "No connection: ${exception.message}");

from("ftp:shop@ftp.example.com/orders?password=RAW({{ftp.password}})"
        + "&passiveMode=true&binary=true&move=done&delay=5000"
        + "&throwExceptionOnConnectFailed=true"
        + "&bridgeErrorHandler=true"
        + "&backoffErrorThreshold=3&backoffMultiplier=12")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="ftp:shop@ftp.example.com/orders?password=RAW({{ftp.password}})&amp;passiveMode=true&amp;binary=true&amp;move=done&amp;delay=5000&amp;throwExceptionOnConnectFailed=true&amp;bridgeErrorHandler=true&amp;backoffErrorThreshold=3&amp;backoffMultiplier=12"/>
  <onException>
    <exception>org.apache.camel.component.file.GenericFileOperationFailedException</exception>
    <handled>
      <constant>true</constant>
    </handled>
    <log loggingLevel="ERROR" message="No connection: ${exception.message}"/>
  </onException>
  <to uri="file:inbox"/>
</route>
```

**YAML**

```yaml
- onException:
    exception:
      - org.apache.camel.component.file.GenericFileOperationFailedException
    handled:
      constant:
        expression: "true"
    steps:
      - log:
          loggingLevel: ERROR
          message: "No connection: ${exception.message}"
- route:
    from:
      uri: ftp:shop@ftp.example.com/orders
      parameters:
        password: "{{ftp.password}}"
        passiveMode: true
        binary: true
        move: done
        delay: 5000
        throwExceptionOnConnectFailed: true
        bridgeErrorHandler: true
        backoffErrorThreshold: 3
        backoffMultiplier: 12
      steps:
        - to:
            uri: file:inbox
```

When it cannot connect, Camel tries three times more in the same poll, with one second in between (`maximumReconnectAttempts` and `reconnectDelay`).

> **Warning**
> With a wrong password, Camel tries again at each poll, twice a second by default. Some servers then lock your account. So set a longer `delay`.

## Timeouts

All values are in milliseconds:

  
| Option | Default | How long Camel waits |
| --- | --- | --- |
| `connectTimeout` | 10 seconds | For the connection |
| `soTimeout` | 5 minutes | For the answer to each command, such as the login |
| `timeout` | 30 seconds | For the next part of a file or a list that it reads. FTP and FTPS only |

When a server stops without a word, such as after a crash or behind a firewall, Camel notices it only after `soTimeout`. So with the defaults, your route can hang for 5 minutes. Set it to a little more than your server needs for an answer:

**Java**

```java
from("ftp:shop@ftp.example.com/orders?password=RAW({{ftp.password}})"
        + "&passiveMode=true&binary=true&move=done&connectTimeout=5000"
        + "&soTimeout=30000")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="ftp:shop@ftp.example.com/orders?password=RAW({{ftp.password}})&amp;passiveMode=true&amp;binary=true&amp;move=done&amp;connectTimeout=5000&amp;soTimeout=30000"/>
  <to uri="file:inbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ftp:shop@ftp.example.com/orders
      parameters:
        password: "{{ftp.password}}"
        passiveMode: true
        binary: true
        move: done
        connectTimeout: 5000
        soTimeout: 30000
      steps:
        - to:
            uri: file:inbox
```

-   **When this happens with one file**, only this file fails. Camel closes the connection, and reads the other files at the next poll.
    
-   **When you write**, there is no timeout for the file itself. Use `tempPrefix`, so that half a file never gets its real name.
    

SFTP counts in another way, see [Timeouts](sftp-connections.md#_timeouts) of SFTP.

## Names With Special Characters

When a name such as `Müller.txt` looks wrong, or is not found, the server uses UTF-8 for names, and Camel does not. Set it:

```text
ftp:shop@ftp.example.com/orders?ftpClient.controlEncoding=UTF-8
```

Or set `ftpClient.autodetectUTF8=true`, and Camel asks the server. For SFTP, it is UTF-8 already, and you can change it with `filenameEncoding`. The option `charset` is for the content of the files, and not for their names.

FTP and FTPS cannot have a line break in a name. The step fails then.

## Options of the FTP Client

FTP and FTPS use the library [Apache Commons Net](https://commons.apache.org/proper/commons-net/). You can set each property of its `FTPClient` and `FTPClientConfig`, with a prefix:

```text
ftp:shop@ftp.example.com/orders?password=RAW(secret)
    &ftpClient.controlKeepAliveReplyTimeout=5000
    &ftpClientConfig.serverLanguageCode=fr
```

`ftpClientConfig` is for servers with an unusual list of files, such as one with dates in French. You can also make it a bean, and set `ftpClientConfig=#myConfig`:

**Java**

```java
@BindToRegistry("myConfig")
public FTPClientConfig myConfig() {
    FTPClientConfig config = new FTPClientConfig();
    config.setServerLanguageCode("fr");
    return config;
}
```

**XML**

```xml
<bean name="myConfig" type="org.apache.commons.net.ftp.FTPClientConfig">
  <properties>
    <property key="serverLanguageCode" value="fr"/>
  </properties>
</bean>
```

**YAML**

```yaml
- beans:
    - name: myConfig
      type: org.apache.commons.net.ftp.FTPClientConfig
      properties:
        serverLanguageCode: fr
```

## Find the Problem

-   After each step that writes, the headers `CamelFtpReplyCode` and `CamelFtpReplyString` have the last answer of the server.
    
-   When an operation fails, the exception is a `GenericFileOperationFailedException`. Its methods `getCode()` and `getReason()` have the answer of the server.
    
-   When no file arrives after the login, set `passiveMode=true`.
    
-   To see all that happens, set the log level of `org.apache.camel.component.file.remote` to `TRACE`.