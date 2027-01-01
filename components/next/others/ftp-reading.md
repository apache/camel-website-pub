# FTP - Reading Files

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to FTP Component](../ftp-component.md)

How to choose the files, and how to read large files, one file, or one folder with several instances of your application. The options are the same for FTP, FTPS and SFTP, if not stated otherwise.

## Which Files

Without an option, you get all files of the folder, but none of the folders below it.

 
| You want | Set |
| --- | --- |
| All files with a name such as `report-*.csv` | `antInclude=report-*.csv` |
| Leave some of them out | `antExclude=*.tmp` |
| Names by a regular expression | `include=report-[0-9]*[.]csv`. Do not use a plus sign in it, as it becomes a space |
| The folders below it too | `recursive=true`, and for the names `antInclude=**/*.csv` |
| The oldest files first | `sortBy=file:modified` |
| At most 10 files in each poll | `maxMessagesPerPoll=10`, with `eagerMaxMessagesPerPoll=false` when you sort |
| Something else | `filter=#myFilter`, with a bean of your own, see below |

In `antInclude`, `?` is one character, `*` is a part of a name, and `**` is any number of folders.

### A Filter of Your Own

_Java-only: the class of the filter_

```java
public class SmallFiles<T> implements GenericFileFilter<T> {
    @Override
    public boolean accept(GenericFile<T> file) {
        return file.isDirectory() || file.getFileLength() < 1_000_000;
    }
}
```

Bind it with a name, such as with `@BindToRegistry("smallFiles")`, and set `filter=#smallFiles`.

## Large Files

By default, the whole file is in memory. For large files, choose one of these:

 
| Set | What happens |
| --- | --- |
| `localWorkDirectory=/tmp/ftp` | Camel saves the file there first. The body is this local file, which Camel deletes at the end |
| `streamDownload=true` | Your route reads directly from the server, and keeps the connection busy until it is done |

The first one is good to save the files. Camel then only renames the local file, and copies nothing:

**Java**

```java
from("ftp:shop@ftp.example.com/orders?password=RAW({{ftp.password}})"
        + "&passiveMode=true&binary=true&move=done"
        + "&localWorkDirectory=/tmp/ftp")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="ftp:shop@ftp.example.com/orders?password=RAW({{ftp.password}})&amp;passiveMode=true&amp;binary=true&amp;move=done&amp;localWorkDirectory=/tmp/ftp"/>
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
        localWorkDirectory: /tmp/ftp
      steps:
        - to:
            uri: file:inbox
```

> **Note**
> After the step `file:inbox`, the local file has moved. So write it once, and before a `multicast`.

## One File by Its Name

You can get a file in the middle of a route, with [Poll Enrich](../eips/pollEnrich-eip.md). The name can come from the message:

**Java**

```java
from("direct:price")
    .pollEnrich()
        .simple("ftp:shop@ftp.example.com/prices"
            + "?password=RAW({{ftp.password}})"
            + "&passiveMode=true&binary=true"
            + "&fileName=${header.item}.txt&useList=false"
            + "&noop=true&idempotent=false"
            + "&ignoreFileNotFoundOrPermissionError=true")
        .timeout(5000)
    .log("Price: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:price"/>
  <pollEnrich timeout="5000">
    <simple>ftp:shop@ftp.example.com/prices?password=RAW({{ftp.password}})&amp;passiveMode=true&amp;binary=true&amp;fileName=${header.item}.txt&amp;useList=false&amp;noop=true&amp;idempotent=false&amp;ignoreFileNotFoundOrPermissionError=true</simple>
  </pollEnrich>
  <log message="Price: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - pollEnrich:
            expression:
              simple:
                expression: "ftp:shop@ftp.example.com/prices?password=RAW({{ftp.password}})&passiveMode=true&binary=true&fileName=${header.item}.txt&useList=false&noop=true&idempotent=false&ignoreFileNotFoundOrPermissionError=true"
            timeout: "5000"
        - log:
            message: "Price: ${body}"
```

 
| Option | Why |
| --- | --- |
| `useList=false` | Camel asks for the file, and not for a list of all files first. Some servers do not allow a list |
| `ignoreFileNotFoundOrPermissionError=true` | A missing file is no error. The body is then `null` |
| `noop=true` and `idempotent=false` | The file stays, and you can get it again |
> **Warning**
> Do not take the name from a sender without a check. With `../`, it could leave the folder. Camel refuses that by default (`jailStartingDirectory=true`), but all files below the folder can be read.

In Java, outside of a route, use a [ConsumerTemplate](../../../manual/consumertemplate.md):

_Java-only: outside of a route_

```java
String price = consumer.receiveBody(
        "ftp:shop@ftp.example.com/prices?password=RAW({{ftp.password}})"
        + "&passiveMode=true&fileName=mug.txt&noop=true&idempotent=false",
        5000, String.class);
```

## Only the Names

With `download=false`, the body is `null`, and the headers, such as `CamelFileName` and `CamelFileLength`, describe the file. So you can look at the files of a server without a download:

**Java**

```java
from("ftp:shop@ftp.example.com/orders?password=RAW({{ftp.password}})"
        + "&passiveMode=true&binary=true&download=false&noop=true"
        + "&idempotent=false&delay=60000")
    .log("${header.CamelFileName}: ${header.CamelFileLength} bytes");
```

**XML**

```xml
<route>
  <from uri="ftp:shop@ftp.example.com/orders?password=RAW({{ftp.password}})&amp;passiveMode=true&amp;binary=true&amp;download=false&amp;noop=true&amp;idempotent=false&amp;delay=60000"/>
  <log message="${header.CamelFileName}: ${header.CamelFileLength} bytes"/>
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
        download: false
        noop: true
        idempotent: false
        delay: 60000
      steps:
        - log:
            message: "${header.CamelFileName}: ${header.CamelFileLength} bytes"
```

For one message with all names, use [Aggregate](../eips/aggregate-eip.md) with `completionFromBatchConsumer`. The properties `CamelBatchIndex`, `CamelBatchSize` and `CamelBatchComplete` say which file of the poll it is.

## Several Instances of Your Application

Two instances that read the same folder also read the same files. There are two ways around it:

-   **Only one reads.** Put `master:` in front of the address, see [Master](../master-component.md). When this instance stops, another one goes on.
    
-   **All read, but never the same file.** They need a common list of files, in a database for example. This is an [idempotent repository](../eips/idempotentConsumer-eip.md). Set `idempotent=true` too, or the repository is not used:
    

**Java**

```java
from("ftp:shop@ftp.example.com/orders?password=RAW({{ftp.password}})"
        + "&passiveMode=true&binary=true&move=done&idempotent=true"
        + "&idempotentRepository=#orderFiles")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="ftp:shop@ftp.example.com/orders?password=RAW({{ftp.password}})&amp;passiveMode=true&amp;binary=true&amp;move=done&amp;idempotent=true&amp;idempotentRepository=#orderFiles"/>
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
        idempotent: true
        idempotentRepository: "#orderFiles"
      steps:
        - to:
            uri: file:inbox
```

An instance puts the path of a file in the list before it reads the file. When your route fails, the path is removed again. To read a file with the same name once more when it has changed, set `idempotentKey=${file:name}-${file:modified}`.

The Idempotent Consumer EIP in your route is no replacement: it comes too late, after the download.

## Read Locks

 
| `readLock` | Description |
| --- | --- |
| `none` | The default. The file is read at once |
| `changed` | Camel waits until the size and the time of the file stay the same for `readLockCheckInterval`, by default 5 seconds. It gives up after `readLockTimeout`, by default 20 seconds, and tries again at the next poll. Empty files are left out, unless you set `readLockMinLength=0` |
| `rename` | Camel reads the file when it can rename it. You need the right to write |

The other ones of the File component, such as `markerFile`, do not work here. The route does not start with them: `ReadLock invalid`.

Camel locks one file after the other. So with many files and `changed`, each one takes 5 seconds. With FTP and FTPS, each check makes a list of the whole folder. When your server can list a single file, `fastExistsCheck=true` is faster.

## Faster

One consumer downloads one file at a time, as it has one connection. To work on several files at once, give them to other threads with [Threads](../eips/threads-eip.md). Then the download stays one after the other, and your steps run in parallel.

Writing is different: several threads can write files with the same step at the same time.

## Folders and Slow Servers

Camel goes into a folder step by step, as some servers allow nothing else. Each step is a command to the server:

 
| Option | What Camel sends to get `one/two/a.txt` |
| --- | --- |
| `stepwise=true`, the default | `CWD one`, `CWD two`, `RETR a.txt`, and then back to the start |
| `stepwise=false` | `RETR one/two/a.txt` |

With many folders, `stepwise=false` is much faster. Use it too when the server does not let you into one of the folders in between.