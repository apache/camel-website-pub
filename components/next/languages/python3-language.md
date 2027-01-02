# Python 3

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel allows [Python 3](https://www.graalvm.org/python/) (GraalPy) to be used as an [Expression](../../../manual/expression.md) or [Predicate](../../../manual/predicate.md) in Camel routes.

This language is distinct from [Python](python-language.md), which uses Jython and is limited to Python 2.7.

For example, you can use Python 3 in a [Predicate](../../../manual/predicate.md) with the [Content-Based Router](../eips/choice-eip.md) EIP.

-   **Category**: Python, Script
-   **Use it as**: Expression or predicate: `python3`
-   **Status**: Preview, since Camel 4.23
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/python3.md)

Add the language to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-python3</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-python3-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-python3` when a route uses the language.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_language_options) (3) | [Message Body](#_generated_body)

## Python 3 Options

The Python 3 language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **resultType** (common) |  | `String` | The class of the result type (type from output). |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

## Message Body

The message body at each side of the Python 3 language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `any` | The body as it is, in the variable body: a Map, a List or an array can be indexed, and other Java objects have no methods unless the language is created with createWithHostAccess(). |
| **Expression result** | `unknown` | What the script returns: a dict as a Map, a list or a tuple as a List, a set as a Set, bytes as bytes, and None as null. A function fails.
With `resultType` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Variables

The following variables are bound by default:

  
| Variable | Type | Description |
| --- | --- | --- |
| body | Object | the message body |
| header | Map | the message headers (same as `headers`) |
| headers | Map | the message headers |
| exchangeProperty | Map | the exchange properties (same as `exchangeProperties`) |
| exchangeProperties | Map | the exchange properties |
| variable | Map | the exchange variables (same as `variables`) |
| variables | Map | the exchange variables |
| exchangeId | String | the exchange id |

The variables have the same names as in the [Groovy](groovy-language.md) language. In default mode only the data variables above are bound; the Camel host objects are bound only with trusted host access.

By default, Python can index Java maps and lists (for example `headers['foo']` or `variables['foo']`) but cannot invoke methods on host objects.

`variables` holds the exchange-scoped variables (for example set with the [Set Variable](../eips/setVariable-eip.md) EIP). Global and route variables, such as `global:foo`, are not in this map, so in default mode a script cannot read them; with trusted host access they can be read with `exchange.getVariable(...)`. Like `headers`, it is the exchange’s own map rather than a copy, so an assignment such as `variables['foo'] = 'bar'` updates the exchange. Such an assignment does not go through `Exchange.setVariable`, so `variables['global:foo'] = 1` sets an exchange variable named `global:foo`, not a global one. Setting a variable to `None` fails, because the variables map does not accept null values.

`exchange`, `camelContext`, `message`, `request` and `exception` are not bound in default mode. Scripts that refer to them raise a Python `NameError`. Those variables are available only when you opt in to trusted host access, as described in [Trusted host access](#_trusted_host_access).

## Security

The default GraalPy context does **not** use `HostAccess.ALL` or `allowAllAccess(true)`. Host method calls on bound objects are denied unless you opt in.

`SandboxPolicy.CONSTRAINED` was evaluated and is **not** the default: it rejects the Java `Map` host access needed for `headers['foo']` and requires redirecting stdout/stderr on both the engine and the context. Primitive-only scripts can use it in a custom `Python3Language`.

The GraalPy context sets `python.PosixModuleBackend` to `java`, so POSIX operations are backed by Java file and system APIs. File I/O, process creation, and socket operations remain restricted because IO is not enabled (`allowIO` is false). That setting is **not** a hard security sandbox. HostAccess restrictions are the security boundary.

### Trusted host access

To allow Python to call public methods on host objects, and to expose Camel host objects as variables, bind a language created with `createWithHostAccess()` before the first usage.

This is a trusted host-access mode, **not** a sandbox. `HostAccess.ALL` lets Python call public methods and fields on bound Java objects. It does **not** enable `allowAllAccess`, Java class lookup, host IO, or process creation. Use it only when you trust the scripts.

> **Warning**
> Trusted host access lets Python call public methods on bound Camel objects such as `camelContext`, `exchange`, and `message`. That includes destructive operations, for example `camelContext.stop()`, `camelContext.getRegistry().bind(...)`, and `exchange.getContext().getExecutorService(...)`. Enable this mode only for fully trusted scripts. Do not use it with Python code taken from untrusted or external input.

In this mode the default variables above remain available, plus:

  
| Variable | Type | Description |
| --- | --- | --- |
| exchange | Exchange | the Exchange |
| camelContext | CamelContext | the CamelContext |
| message | Message | the message |
| request | Message | the message (same as `message`) |
| exception | Exception | the exception if the exchange failed (or the caught exception in an error handler), otherwise `None` |

```java
Python3Language python3 = Python3Language.createWithHostAccess();
camelContext.getRegistry().bind("python3", python3);
```

## Usage

**Java**

```java
import static org.apache.camel.language.python3.Python3Language.python3;

public class MyRouteBuilder extends RouteBuilder {
    @Override
    public void configure() {
        from("direct:start")
            .choice()
                .when().python3("body == 'Hello'").to("mock:hello")
                .otherwise().to("mock:other");
    }
}
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <choice>
    <when>
      <python3>body == 'Hello'</python3>
      <to uri="mock:hello"/>
    </when>
    <otherwise>
      <to uri="mock:other"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - choice:
            when:
              - expression:
                  python3:
                    expression: 'body == ''Hello'''
                steps:
                  - to:
                      uri: mock:hello
            otherwise:
              steps:
                - to:
                    uri: mock:other
```

Python 3 syntax is supported, including f-strings:

```python
f'Hello {body}'
```

You can load the script from an external resource with the `resource:scheme:location` syntax, for example `resource:classpath:myscript.py` or `resource:file:/path/to/script.py`.

> **Warning**
> Do not derive `resource:classpath:` or `resource:file:` paths from untrusted input such as message headers or query parameters. A path taken from untrusted data can cause Camel to load and evaluate an unexpected Python script.

## Dependencies

`camel-python3` implements the Python 3 language with GraalPy. The GraalPy runtime (language + standard library + Truffle) is large, on the order of 100+ MB of JARs. That is expected for embedding CPython-compatible Python 3 on the JVM.

GraalPy 25.x embeds CPython 3.12. On JDK 24+ you may need `--enable-native-access=ALL-UNNAMED` (the unit tests already set this). GraalPy is skipped on `s390x` and `ppc64le` in the same way as camel-javascript.

GraalPy is licensed under MIT, the Python Software Foundation License, and the Universal Permissive License (UPL), which are ASF Category A licenses.