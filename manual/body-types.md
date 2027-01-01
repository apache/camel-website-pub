# Message Body Types

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Available as of Camel 4.24**

The body of a message changes on its way through a route. It can be a file first, then text, then a `Map`. When a step gets a body that it cannot use, the message fails. Camel can find this mistake before the route runs.

## Example

This route reads orders as JSON, writes the name of the customer to the log, and copies the order to another folder. It has a mistake:

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - unmarshal:
            json: {}
        - log:
            message: "Order of ${body[customer]}"
        - to:
            uri: file:outbox
```

Follow the body through the route, and you see it:

```text
  from: file:inbox
      │   file          the file consumer gives the file it read
      ▼
  unmarshal: json       needs text, bytes, a stream or a file       ✓
      │   Map or List   the parsed JSON
      ▼
  log                   needs any body                              ✓
      │   Map or List   log leaves the body as it was
      ▼
  to: file:outbox       needs text, bytes, a stream or a file       ✗
                        ⚠ the body is a Map or a List: add marshal: json before this step
```

You do not have to do this yourself. Camel CLI does it with `camel validate source`, and the source editor of the CLI does it when you save a file:

```text
Line 10: to: file needs the body as text, bytes, a stream or a file, but the body
here is parsed data (a Map or a List), not text - unmarshal: json turns the text
into data: add marshal: json before this step
```

The editor marks the line, and the Error panel says what is wrong. The notes on the right were added for this page:

![The orders route in the source editor of the Camel CLI: the to line is marked, and the Error panel says that the file producer needs text, bytes, a stream or a file, but the body is parsed data after unmarshal json](_images/jbang/camel-tui-source-body-type-problem.png)

With this step before the `to`, the body is text again:

```yaml
- marshal:
    json: {}
```

## Typical Mistakes

 
| Mistake | What to do |
| --- | --- |
| You send parsed data to a component that needs text, such as `file` | Add a `marshal` before it |
| You read a field, such as `${body[customer]}`, but the body is still a file or text | Add an `unmarshal` before it |
| You read a field after a `marshal` | Read it before the `marshal`, and keep it in a [variable](variables.md) |
| You `unmarshal` twice | Remove the second one: the body is data already |

The validator does not know every body. It cannot know what an HTTP server sends, for example, and then it says nothing. See [Validation](camel-jbang-validation.md) for more.

## What a Step Needs and Leaves

The page of each component, data format, language and EIP has a section _Message Body_. It has the body that the step needs, and the one that it leaves. `camel doc` has the same table:

```bash
camel doc file
camel doc xslt
camel doc eip:split
```

An option can change the body. For example, `xslt` leaves text, and with `output=bytes` it leaves a `byte[]`. When an option has the name of a class, such as `resultType` of a language or `outputClass` of `sql`, the body is an object of this class.

## The Kinds of Body

  
| Carrier | The body is | Kind at runtime |
| --- | --- | --- |
| `null` | No body. | `null` |
| `text` | A `String`. | `payload` |
| `bytes` | A `byte[]`. | `payload` |
| `stream` | An `InputStream`, a `Reader`, or the stream cache of Camel. | `payload` |
| `file` | A file: the `GenericFile` of the file consumers, a `java.io.File` or a `Path`. | `payload` |
| `value` | A single value: a number, a boolean or an enum. | `payload` |
| `map` | A `java.util.Map`, such as a JSON object parsed, or a row of a query. | `data` |
| `pojo` | Another Java object, such as a DOM `Document` or a class a payload is unmarshalled into. | `data` |
| `list` | A `List`, another `Collection` or an array, such as a JSON array parsed, or the rows of a query. | `collection` |
| `iterator` | An `Iterator`, read once, element by element, with no size and no index. | `collection` |

Three more words are in the tables:

-   `unchanged`: the step does not change the body.
    
-   `any`: the step takes any body.
    
-   `unknown`: nobody can know the body before the route runs, because it comes from another system or from your own class.
    

The last column is what Camel records while it runs, see [below](#_at_runtime).

## See the Bodies While Camel Runs

With the message history on, such as with `camel run --dev`, Camel records the types and kinds of the bodies each step has been reached with:

-   [Message History](../components/4.22.x/eips/message-history.md) explains the kinds, the `BodyTypeRegistry`, the `body-type` dev console and the JMX attributes.
    
-   `camel cmd route-structure` shows them per step (see [Diagnostics](camel-jbang-diagnostics.md)), as do the [diagram](camel-jbang-tui-diagram.md#_body_types) and the [source editor](camel-jbang-tui-source-editor.md#_body_types) of the Camel CLI.
    
-   The route coverage report of the [Camel Report Maven Plugin](camel-report-maven-plugin.md) shows the body types the tests reached each step with, and can fail the build on a step reached with bodies of more than one kind.
    

For example, the route coverage report of tests that sent two messages, where only one was parsed before the `to`:

```bash
mvn camel-report:route-coverage -Dcamel.bodyTypes=true
```

```text
  Line #       Count    Route          Body types
  ------       -----    -----          ----------
       3           2    from
       4           2      unmarshal    String
       7           2      to           LinkedHashMap | String (data and payload)
```

The `to` has been reached with a `LinkedHashMap` (data) by one message and a `String` (a payload) by the other, so it works for some messages only. The body types in the catalog tell this before the route runs; the ones recorded at runtime show what the messages really brought.

## Ask an AI Assistant

An AI assistant with the [MCP server](camel-jbang-mcp.md) of Camel CLI knows the body types, too. It can correct a route, and it can check a route that it has written itself:

```text
You:        Is something wrong with my route in orders.camel.yaml?
            The files never show up in outbox.

Assistant:  (calls camel_validate_source)
            Yes. unmarshal: json turns each file into a Map, and the file
            component cannot write a Map. Add marshal: json before the to.
            If the route only copies the files, remove the unmarshal instead.
```

In the source editor of Camel CLI, **Shift+F8** asks the AI to correct the line.

## See Also

-   [Body Types Reference](body-types-reference.md), for authors of tools, components and Kamelets
    
-   [Messages and Data Transformation](message-transformation.md)
    
-   [Type Converter](type-converter.md), which changes the Java type of a body, such as from a file to a `String`