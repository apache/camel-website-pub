# File - Writing Files

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to the File component](../file-component.md)

Names, subfolders, and what happens when the file exists already.

> **Note**
> This page is about files on disk. Most of it is the same for [FTP](../ftp-component.md), [SFTP](../sftp-component.md) and the other components for remote files.

## The Name of the File

The name can have a path. Then the file is written to this subfolder, which Camel creates:

**Java**

```java
from("direct:order")
    .to("file:orders?fileName=${date:now:yyyy}/${header.customer}/order.json");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <to uri="file:orders?fileName=${date:now:yyyy}/${header.customer}/order.json"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - to:
            uri: file:orders
            parameters:
              fileName: "${date:now:yyyy}/${header.customer}/order.json"
```

Camel takes the name from the first of these that is there:

1.  The option `fileName`, an expression in the [File Language](../languages/file-language.md)
    
2.  The header `CamelOverruleFileName`, for one file only. Camel removes it after the file is written
    
3.  The header `CamelFileName`. A route that reads files has it already, so the name stays the same
    
4.  The id of the message
    

A text in the header `CamelFileName` is the name as it is. Camel does not evaluate an expression in it. So set the header with an expression in the route, such as `setHeader` with `simple`.

After the step, the header `CamelFileNameProduced` has the complete name of the file.

When the file name has the folders of the file that was read, and you want all files in one folder, use `flatten=true`. Then `sub/bar.txt` is written as `bar.txt`.

## When the File Exists Already

 
| `fileExist` | What happens |
| --- | --- |
| `Override` | The file is replaced. This is the default |
| `Append` | The body is added at the end |
| `Fail` | The message fails with a `GenericFileOperationFailedException` |
| `Ignore` | The old file stays. The new one is not written, without an error |
| `Move` | The old file is moved to the name of `moveExisting`. Then the new one is written |
| `TryRename` | Only with a [temporary name](#_writing_file_through_the_temporary_directory_relative_to_the_final_destination): Camel does not check whether the file exists, which is faster on some file systems |

For example, to keep the old reports in the folder `old`, each with its time:

```text
file:reports?fileName=report.txt&fileExist=Move&moveExisting=${file:parent}/old/${file:onlyname.noext}-${date:now:yyyyMMddHHmmss}.txt
```

### Add to a File

Camel does not add a new line by itself. Use `appendChars`:

**Java**

```java
from("direct:line")
    .to("file:logs?fileName=orders.log&fileExist=Append&appendChars=\\n");
```

**XML**

```xml
<route>
  <from uri="direct:line"/>
  <to uri="file:logs?fileName=orders.log&amp;fileExist=Append&amp;appendChars=\n"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:line
      steps:
        - to:
            uri: file:logs
            parameters:
              fileName: orders.log
              fileExist: Append
              appendChars: "\\n"
```

Two messages at the same time are not mixed in the file, as one `to` step writes to the same name one at a time. But their order is not fixed, such as in a [Split](../eips/split-eip.md) with `parallelProcessing`. To write lines in order, or a CSV file with one header line, collect them first, with the aggregation strategy of the Split or an [Aggregate](../eips/aggregate-eip.md), and write one message. This is also much faster.

## When Others Read the File

Another application should not read the file before it is complete. So let Camel write it with another name first, and then rename it:

 
| Option | What happens |
| --- | --- |
| `tempPrefix=tmp-` | Camel writes `tmp-order.txt`, and renames it to `order.txt` |
| `tempPrefix=/../progress/` | Camel writes the file in the folder `progress` next to yours, and moves it. Use this when the other application reads all files of the folder |
| `tempFileName=${file:name.noext}.part` | The complete temporary name, here `order.part`. It is relative to the folder of the file |

### Done Files

Or write a second, empty file to say that the first one is complete:

 
| `doneFileName` | The done file for `order.txt` |
| --- | --- |
| `${file:name}.done` | `order.txt.done` |
| `done-${file:name}` | `done-order.txt` |
| `${file:name.noext}.done` | `order.done` |
| `done` | `done`, always the same |

Only `${file:name}` and `${file:name.noext}` are possible.

## More Options for Writing

 
| Option | What it does |
| --- | --- |
| `checksumFileAlgorithm=SHA-256` | Writes the checksum to a second file, here `order.txt.SHA-256`, and sets the header `CamelFileChecksum`. Without the second file with `checksumWriteFile=false` |
| `chmod=640`, `chmodDirectory=750` | The permissions of the file, and of folders that Camel creates. Not on Windows |
| `keepLastModified=true` | The new file gets the time of the file that was read |
| `allowNullBody=true` | A message without a body writes an empty file. By default, it fails |
| `charset=iso-8859-1` | The encoding of a text, see [Charsets](file-charset.md) |

A large file is copied as a stream, and not loaded into memory, when the body is a file or a stream.