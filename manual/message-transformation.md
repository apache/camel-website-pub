# Messages and Data Transformation

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Systems rarely agree on a format: one sends CSV files, another wants JSON, a third needs XML in a certain shape. This page helps you pick the part of Camel that changes the message for you.

## Which one to use

  
| You want to | Use | Example |
| --- | --- | --- |
| Read the body as another Java type | [Type Converter](type-converter.md): automatic, or with the [Convert Body To](../components/4.22.x/eips/convertBodyTo-eip.md) EIP | A file as a `String`, a `String` as an `InputStream` |
| Turn text or bytes into Java objects, and back | [Data Format](data-format.md), with the [Unmarshal](../components/4.22.x/eips/unmarshal-eip.md) and [Marshal](../components/4.22.x/eips/marshal-eip.md) EIPs | JSON to a `Map`, CSV to a list of rows, Java objects to XML |
| Compute a new body from the message | An [expression](expression.md) in one of the [languages](languages.md), with the [Set Body](../components/4.22.x/eips/setBody-eip.md) or [Transform](../components/4.22.x/eips/transform-eip.md) EIP | Pick a field with JSONPath, build a small text with Simple |
| Fill in a document from a template | [Template Engines](template-engines.md) | An email in HTML with FreeMarker, an XSLT stylesheet for XML |
| Write the transformation in Java | A [Processor](processor.md) or a [bean](bean-integration.md) | Rules that are easier to read as code |
| Declare the types a route takes and returns, and let Camel transform the message | [Transformer](transformer.md), and [Validator](validator.md) to check the content | A route that takes JSON and must get valid orders |

To try a transformation without writing the whole route, use the `camel transform` commands, see [Data Transformation](camel-jbang-transforming.md) in the Camel CLI documentation.

## Know what the body is

A step fails when the body is not of a kind it can take, such as a `Map` that goes to a file. [Message Body Types](body-types.md) explains which body each step needs and leaves.

A body can also be a stream, which can be read only once. Camel caches streams by default, so later steps can read them again, see [Stream caching](stream-caching.md). For files and messages of many megabytes, read [Large payloads](large-payloads.md) first, so they do not end up in memory.

## Keep a value for later

To keep a value while the body changes, store it in a [variable](variables.md). Do not use a message header for it: headers are sent to the next system.