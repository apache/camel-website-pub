# Languages Index

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Index of Camel expression and predicate languages.

# Expression Languages

Below is the list of expression languages that are provided by Apache Camel.

Number of Languages: 28 in 21 JAR artifacts (0 deprecated)

  
| Language | Description | Status |
| --- | --- | --- |
| [Bean Method](bean-language.md) `camel-bean` | Calls a Java bean method (Core, Java) | Stable, since 1.3 |
| [Constant](constant-language.md) `camel-core-languages` | A fixed value set only once during the route startup (Core) | Stable, since 1.5 |
| [DataSonnet](datasonnet-language.md) `camel-datasonnet` | To use DataSonnet scripts for message transformations (Transformation, JSON) | Stable, since 3.7 |
| [ExchangeProperty](exchangeProperty-language.md) `camel-core-languages` | Gets a property from the Exchange (Core) | Stable, since 2.0 |
| [File](file-language.md) `camel-core-languages` | File related capabilities for the Simple language (Core, Java) | Stable, since 1.1 |
| [Groovy](groovy-language.md) `camel-groovy` | Evaluates a Groovy script (Script) | Stable, since 1.3 |
| [Header](header-language.md) `camel-core-languages` | Gets a header from the Exchange (Core) | Stable, since 1.5 |
| [HL7 Terser](hl7terser-language.md) `camel-hl7` | Get the value of a HL7 message field specified by terse location specification syntax (HL7, Health) | Stable, since 2.11 |
| [Jactl](jactl-language.md) `camel-jactl` | Evaluates a Jactl script (Script) | Stable, since 4.22 |
| [Java](java-language.md) `camel-joor` | Evaluates a Java (Java compiled once at runtime) expression (Java, Script) | Stable, since 4.3 |
| [JavaScript](js-language.md) `camel-javascript` | Evaluates a JavaScript expression (JavaScript, Script) | Stable, since 3.20 |
| [JQ](jq-language.md) `camel-jq` | Evaluates a JQ expression against a JSON message body (JSON, Transformation) | Stable, since 3.18 |
| [JSONPath](jsonpath-language.md) `camel-jsonpath` | Evaluates a JSONPath expression against a JSON message body (JSON) | Stable, since 2.13 |
| [MVEL](mvel-language.md) `camel-mvel` | Evaluates a MVEL template (Java) | Stable, since 2.0 |
| [OpenFeature](openfeature-language.md) `camel-openfeature` | Evaluate a feature flag as a boolean predicate (Cloud) | Preview, since 4.23 |
| [Python](python-language.md) `camel-python` | Evaluates a Python expression (Python, Script) | Experimental, since 3.19 |
| [Python 3](python3-language.md) `camel-python3` | Evaluates a Python 3 expression (Python, Script) | Preview, since 4.23 |
| [QuickJS](quickjs-language.md) `camel-quickjs` | Evaluates a JavaScript expression using QuickJS4J (JavaScript, Script) | Preview, since 4.23 |
| [Ref](ref-language.md) `camel-core-languages` | Uses an existing expression from the registry (Core) | Stable, since 2.8 |
| [Semantic Evaluation](semantic-language.md) `camel-semantic` | Invoke named evaluations of message content to produce boolean decisions, categories, scores and label sets through provider adapters (AI) | Preview, since 4.23 |
| [Simple](simple-language.md) `camel-core-languages` | Evaluates a Camel simple expression (Core, Java) | Stable, since 1.1 |
| [SpEL](spel-language.md) `camel-spring` | Evaluates a Spring expression (SpEL) (Spring) | Stable, since 2.7 |
| [Tokenize](tokenize-language.md) `camel-core-languages` | Tokenize text payloads using delimiter patterns (Core) | Stable, since 2.0 |
| [TypeSafe AI](typesafe-ai-language.md) `camel-typesafe-ai` | Evaluate a Noul question with the TypeSafe AI decision API (AI) | Preview, since 4.23 |
| [Variable](variable-language.md) `camel-core-languages` | Gets a variable (Core) | Stable, since 4.4 |
| [XML Tokenize](xtokenize-language.md) `camel-stax` | Tokenize XML payloads (Core, XML) | Stable, since 2.14 |
| [XPath](xpath-language.md) `camel-xpath` | Evaluates an XPath expression against an XML payload (Core, XML) | Stable, since 1.1 |
| [XQuery](xquery-language.md) `camel-saxon` | Evaluates an XQuery expressions against an XML payload (XML, Transformation) | Stable, since 1.0 |