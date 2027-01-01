# Exec

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Runs a program of the operating system, such as `git` or a script of your own. The body of the message is the input of the program, and its output is the new body.

-   **Category**: Core
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.3
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/exec.md), [Quarkus](../../camel-quarkus/next/reference/extensions/exec.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-exec</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-exec-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-exec</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-exec` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (12) | [Component Options](#_generated_component) (7) | [Message Headers](#_generated_headers) (11) | [Message Body](#_generated_body)

## Example

This route counts the words of a file on Linux or macOS:

**Java**

```java
from("direct:count")
    .to("exec:wc?args=-w words.txt")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:count"/>
  <to uri="exec:wc?args=-w words.txt"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:count
      steps:
        - to:
            uri: exec:wc
            parameters:
              args: "-w words.txt"
        - log:
            message: "${body}"
```

The log has `3 words.txt`.

A program can also read the body, as its standard input. This route sorts the lines of each file:

**Java**

```java
from("file:lists")
    .to("exec:sort")
    .to("file:sorted");
```

**XML**

```xml
<route>
  <from uri="file:lists"/>
  <to uri="exec:sort"/>
  <to uri="file:sorted"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:lists
      steps:
        - to:
            uri: exec:sort
        - to:
            uri: file:sorted
```

## When the Program Fails

> **Warning**
> By default, your route goes on when the program fails. There is only an error in the log. Set `exitValues=0`, so that the message fails.

 
| What happens | What you get |
| --- | --- |
| The program ends with an error | The header `CamelExecExitValue` has the number, which is not 0. The header `CamelExecStderr` has the error text. With `exitValues=0`, the message fails with an `ExecException` |
| The program does not end | Camel waits for ever. Set `timeout`, in milliseconds. Then Camel stops the program, the header `CamelExecTimedOut` is `true`, and the message fails only when you also set `exitValues` |
| There is no such program | The message fails with an `ExecException` |

So this is a good start for a real route:

**Java**

```java
from("direct:backup")
    .to("exec:./backup.sh?exitValues=0&timeout=60000")
    .log("Backup is done: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:backup"/>
  <to uri="exec:./backup.sh?exitValues=0&amp;timeout=60000"/>
  <log message="Backup is done: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:backup
      steps:
        - to:
            uri: exec:./backup.sh
            parameters:
              exitValues: 0
              timeout: 60000
        - log:
            message: "Backup is done: ${body}"
```

## Arguments and the Shell

 
| What you need | How |
| --- | --- |
| An argument with a space in it | Put it in quotes: `args=-m "first try"` |
| Another folder | `workingDir=/data` |
| The program writes its result to a file | `outFile=result.txt`. Then the body is the content of this file |
| A pipe, `*`, or commands of the shell | Start the shell: `exec:sh?args=-c "ls *.txt | wc -l"`. On Windows: `exec:cmd?args=/C dir` |

Camel starts the program itself and not with a shell. So a pipe in `args` is only text for the program.

## Arguments From the Message

Headers such as `CamelExecCommandArgs` can replace the options of the endpoint. Camel ignores them by default, and logs a warning. This is a protection, as headers often come from outside, such as from an HTTP request. When you set the header in your own route, turn them on with `allowControlHeaders=true`:

**Java**

```java
from("direct:log")
    .setHeader("CamelExecCommandArgs", constant("log --oneline -5"))
    .to("exec:git?allowControlHeaders=true");
```

**XML**

```xml
<route>
  <from uri="direct:log"/>
  <setHeader name="CamelExecCommandArgs">
    <constant>log --oneline -5</constant>
  </setHeader>
  <to uri="exec:git?allowControlHeaders=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:log
      steps:
        - setHeader:
            name: CamelExecCommandArgs
            expression:
              constant:
                expression: log --oneline -5
        - to:
            uri: exec:git
            parameters:
              allowControlHeaders: true
```

> **Warning**
> Never make the program or its arguments from data that comes from outside. Whoever can choose them can run any program on your server. Give such data to the program as the body instead.

## The Result

The body is an `ExecResult`. It becomes a `String`, a `byte[]`, an `InputStream` or an XML `Document` when you ask for it, such as with `${bodyAs(String)}` or `convertBodyTo`. In Java, it also has the output, the error text and the exit value.

When a program writes its result to the error output, set `useStderrOnEmptyStdout=true`.

## URI Format

```
exec:executable[?options]
```

The `executable` is the name of a program, which the operating system looks for in its path, or the path of a file, such as `./backup.sh` or `C:/Program Files/app/app.exe`.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Exec endpoint is configured using URI syntax:

```
exec:executable
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **executable** (producer) | **Required** The executable to run: a command name, which the operating system looks up in the system path, or the file path of the executable. The command does not run in a shell, so a shell built-in command such as echo needs the shell as the executable, for example cmd with args=/C echo hello on Windows. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **args** (producer) | The arguments to pass to the executable, separated by spaces. An argument enclosed in single or double quotes is kept as one argument, even if it contains spaces, and the quotes are removed. The arguments are passed to the process as they are: there is no shell, so wildcards, variables and redirections are not expanded. |  | String |
| **commandLogLevel** (producer) | 
The logging level of the log lines that show the command before it runs and its exit value after it ran. A non-zero exit value that exitValues does not list, and a timeout, are also logged at ERROR level, whatever this level is.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | DEBUG | LoggingLevel |
| **exitValues** (producer) | Comma-separated list of the exit values that count as success, for example 0,1. When the process exits with another value, the exchange fails with an ExecException that holds the standard output, the standard error and the exit value. When not set, the exit value is not checked: the message continues with any exit value, which is in the CamelExecExitValue header. |  | String |
| **outFile** (producer) | The path of a file, written by the command, whose content is the output of the command: the ExecResult in the message body then converts to the content of this file instead of the standard output (stdout). A relative path is resolved against the working directory of the JVM, not against workingDir. The file is read when the body is converted, and the conversion fails if the file does not exist. |  | String |
| **timeout** (producer) | The timeout, in milliseconds, for the command to finish. When the timeout is reached, the process is destroyed (Process.destroy()) and the message continues with the exit value of the destroyed process and the CamelExecTimedOut header set to true: no exception is raised unless exitValues is set and does not contain that value. The value must be positive. When not set, there is no timeout. |  | long |
| **useStderrOnEmptyStdout** (producer) | Whether the ExecResult in the message body converts to the standard error (stderr) of the command when the command wrote nothing to the standard output (stdout). Has no effect when outFile is set. | false | boolean |
| **workingDir** (producer) | The working directory of the command. A relative path is resolved against the working directory of the JVM. When not set, the command runs in the working directory of the JVM. The execution fails with an ExecException when the directory does not exist. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **allowControlHeaders** (advanced) | Whether the CamelExecCommandExecutable, CamelExecCommandArgs, CamelExecCommandOutFile, CamelExecCommandWorkingDir, CamelExecCommandTimeout, CamelExecExitValues, CamelExecUseStderrOnEmptyStdout and CamelExecCommandLogLevel headers override the matching endpoint options. When false (the default since Camel 4.20), these headers are ignored and left on the message, and a WARN is logged once per endpoint. When true, these headers are used and removed from the message. Enable only when the route sets these headers itself, not when they can come from an untrusted sender. | false | boolean |
| **binding** (advanced) | A custom org.apache.camel.component.exec.ExecBinding that creates the command from the message and the endpoint options, and writes the ExecResult to the message. The default is DefaultExecBinding. |  | ExecBinding |
| **commandExecutor** (advanced) | A custom org.apache.camel.component.exec.ExecCommandExecutor that runs the command. When not set, a new default executor is created for each message: it runs the command with the Apache Commons Exec DefaultExecutor, reads the standard output and the standard error into memory, and registers a JVM shutdown hook while the command runs, so that the process is destroyed when the JVM exits. |  | ExecCommandExecutor |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.exec.`

All 7 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **timeout** (producer) | The timeout, in milliseconds, for the command to finish. When the timeout is reached, the process is destroyed (Process.destroy()) and the message continues with the exit value of the destroyed process and the CamelExecTimedOut header set to true: no exception is raised unless exitValues is set and does not contain that value. The value must be positive. When not set, there is no timeout. |  | long |
| **workingDir** (producer) | The working directory of the command. A relative path is resolved against the working directory of the JVM. When not set, the command runs in the working directory of the JVM. The execution fails with an ExecException when the directory does not exist. |  | String |
| **allowControlHeaders** (advanced) | Whether the CamelExecCommandExecutable, CamelExecCommandArgs, CamelExecCommandOutFile, CamelExecCommandWorkingDir, CamelExecCommandTimeout, CamelExecExitValues, CamelExecUseStderrOnEmptyStdout and CamelExecCommandLogLevel headers override the matching endpoint options. When false (the default since Camel 4.20), these headers are ignored and left on the message, and a WARN is logged once per endpoint. When true, these headers are used and removed from the message. Enable only when the route sets these headers itself, not when they can come from an untrusted sender. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **binding** (advanced) | A custom org.apache.camel.component.exec.ExecBinding that creates the command from the message and the endpoint options, and writes the ExecResult to the message. The default is DefaultExecBinding. |  | ExecBinding |
| **commandExecutor** (advanced) | A custom org.apache.camel.component.exec.ExecCommandExecutor that runs the command. When not set, a new default executor is created for each message: it runs the command with the Apache Commons Exec DefaultExecutor, reads the standard output and the standard error into memory, and registers a JVM shutdown hook while the command runs, so that the process is destroyed when the JVM exits. |  | ExecCommandExecutor |

## Message Headers

The Exec component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelExecCommandExecutable** (in) Constant: [`EXEC_COMMAND_EXECUTABLE`](https://javadoc.io/doc/org.apache.camel/camel-exec/latest/org/apache/camel/component/exec/ExecBinding.html#EXEC_COMMAND_EXECUTABLE) | The executable to run, instead of the executable in the endpoint URI. Requires allowControlHeaders=true on the endpoint or component (the default is false since Camel 4.20); otherwise the header is ignored. |  | String |
| **CamelExecCommandArgs** (in) Constant: [`EXEC_COMMAND_ARGS`](https://javadoc.io/doc/org.apache.camel/camel-exec/latest/org/apache/camel/component/exec/ExecBinding.html#EXEC_COMMAND_ARGS) | The arguments to pass to the executable, instead of the args option. A java.util.List of String is used as is, one element per argument. Any other value is converted to a String and split at spaces like the args option. Requires allowControlHeaders=true on the endpoint or component (the default is false since Camel 4.20); otherwise the header is ignored. |  | List or String |
| **CamelExecCommandOutFile** (in) Constant: [`EXEC_COMMAND_OUT_FILE`](https://javadoc.io/doc/org.apache.camel/camel-exec/latest/org/apache/camel/component/exec/ExecBinding.html#EXEC_COMMAND_OUT_FILE) | The path of a file, written by the command, whose content is the output of the command, instead of the outFile option. Requires allowControlHeaders=true on the endpoint or component (the default is false since Camel 4.20); otherwise the header is ignored. |  | String |
| **CamelExecCommandWorkingDir** (in) Constant: [`EXEC_COMMAND_WORKING_DIR`](https://javadoc.io/doc/org.apache.camel/camel-exec/latest/org/apache/camel/component/exec/ExecBinding.html#EXEC_COMMAND_WORKING_DIR) | The working directory of the command, instead of the workingDir option. Requires allowControlHeaders=true on the endpoint or component (the default is false since Camel 4.20); otherwise the header is ignored. |  | String |
| **CamelExecCommandTimeout** (in) Constant: [`EXEC_COMMAND_TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-exec/latest/org/apache/camel/component/exec/ExecBinding.html#EXEC_COMMAND_TIMEOUT) | The timeout, in milliseconds, for the command to finish, instead of the timeout option. Requires allowControlHeaders=true on the endpoint or component (the default is false since Camel 4.20); otherwise the header is ignored. |  | long |
| **CamelExecExitValues** (in) Constant: [`EXEC_COMMAND_EXIT_VALUES`](https://javadoc.io/doc/org.apache.camel/camel-exec/latest/org/apache/camel/component/exec/ExecBinding.html#EXEC_COMMAND_EXIT_VALUES) | Comma-separated list of the exit values that count as success, instead of the exitValues option. Requires allowControlHeaders=true on the endpoint or component (the default is false since Camel 4.20); otherwise the header is ignored. |  | String |
| **CamelExecStderr** (out) Constant: [`EXEC_STDERR`](https://javadoc.io/doc/org.apache.camel/camel-exec/latest/org/apache/camel/component/exec/ExecBinding.html#EXEC_STDERR) | The standard error (stderr) of the command, as an InputStream, or null when the command wrote nothing to it. |  | InputStream |
| **CamelExecExitValue** (out) Constant: [`EXEC_EXIT_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-exec/latest/org/apache/camel/component/exec/ExecBinding.html#EXEC_EXIT_VALUE) | The value of this header is the _exit value_ of the executable. Non-zero exit values typically indicate abnormal termination. Note that the exit value is OS-dependent. |  | int |
| **CamelExecTimedOut** (out) Constant: [`EXEC_TIMED_OUT`](https://javadoc.io/doc/org.apache.camel/camel-exec/latest/org/apache/camel/component/exec/ExecBinding.html#EXEC_TIMED_OUT) | Whether the command did not finish within the timeout and was destroyed. The CamelExecExitValue header then holds the exit value of the destroyed process (for example 143 on Linux), not a value that the command returned. |  | boolean |
| **CamelExecUseStderrOnEmptyStdout** (in) Constant: [`EXEC_USE_STDERR_ON_EMPTY_STDOUT`](https://javadoc.io/doc/org.apache.camel/camel-exec/latest/org/apache/camel/component/exec/ExecBinding.html#EXEC_USE_STDERR_ON_EMPTY_STDOUT) | Whether the ExecResult in the message body converts to the standard error (stderr) when the command wrote nothing to the standard output (stdout), instead of the useStderrOnEmptyStdout option. Requires allowControlHeaders=true on the endpoint or component (the default is false since Camel 4.20); otherwise the header is ignored. |  | boolean |
| **CamelExecCommandLogLevel** (in) Constant: [`EXEC_COMMAND_LOG_LEVEL`](https://javadoc.io/doc/org.apache.camel/camel-exec/latest/org/apache/camel/component/exec/ExecBinding.html#EXEC_COMMAND_LOG_LEVEL) | The logging level of the log lines that show the command and its exit value (TRACE, DEBUG, INFO, WARN, ERROR or OFF), instead of the commandLogLevel option. Requires allowControlHeaders=true on the endpoint or component (the default is false since Camel 4.20); otherwise the header is ignored. |  | String |

## Message Body

The message body at each side of the Exec component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The standard input of the command, when the body converts to a stream: text, bytes, a stream or a file. Another body, or no body, runs the command without input. |
| **Producer output** | `pojo` (`org.apache.camel.component.exec.ExecResult`) | The ExecResult, with the exit value and the standard error in headers. It converts to the text, bytes or stream of the standard output, of the outFile when set, or of the standard error with useStderrOnEmptyStdout.
Not known when `binding` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).