# Semantic Evaluation

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Ask a model a question about a message, and get an answer that your route can use at once: yes or no, one of your categories, or a number. You do not have to make sense of a text.

-   **Category**: AI
-   **Use it as**: Expression or predicate: `language` with the name `semantic`
-   **Status**: Preview, since Camel 4.23
-   **Runtimes**: Camel Main
-   **Configure it**: `camel.language.semantic.*` in `application.properties`, see [the options](#_language_configuration)

Add the language to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-semantic</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-semantic` when a route uses the language.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_language_options) (3) | [Language Configuration](#_language_configuration) (1) | [Message Body](#_generated_body)

## Example

Each message goes into the folder of the department that should answer it:

**Java**

```java
import static org.apache.camel.semantic.SemanticEvaluationsBuilder.semanticEvaluations;

semanticEvaluations(this)
    .evaluation("department").expert("model").type("choice")
        .instructions("Which department should answer this message?")
        .criterion("billing", "Invoices, payments and refunds")
        .criterion("technical", "Errors and questions about how to use it")
        .criterion("sales", "Prices and new orders")
    .register();

from("file:inbox")
    .convertBodyTo(String.class)
    .setVariable("department").language("semantic", "ref:department")
    .toD("file:departments/${variable.department}");
```

**XML**

```xml
<routes>
  <semantic>
    <evaluation name="department" expert="model" type="choice">
      <instructions>Which department should answer this message?</instructions>
      <criterion key="billing" value="Invoices, payments and refunds"/>
      <criterion key="technical" value="Errors and questions about how to use it"/>
      <criterion key="sales" value="Prices and new orders"/>
    </evaluation>
  </semantic>
  <route>
    <from uri="file:inbox"/>
    <convertBodyTo type="String"/>
    <setVariable name="department">
      <language language="semantic">ref:department</language>
    </setVariable>
    <toD uri="file:departments/${variable.department}"/>
  </route>
</routes>
```

**YAML**

```yaml
- semantic:
    evaluation:
      department:
        expert: model
        type: choice
        instructions: Which department should answer this message?
        criteria:
          billing: Invoices, payments and refunds
          technical: Errors and questions about how to use it
          sales: Prices and new orders
- route:
    from:
      uri: file:inbox
      steps:
        - convertBodyTo:
            type: String
        - setVariable:
            name: department
            expression:
              language:
                language: semantic
                expression: ref:department
        - toD:
            uri: file:departments/${variable.department}
```

```properties
camel.beans.model = #class:org.apache.camel.semantic.openai.OpenAIDecisionsSemanticAdapter
camel.component.openai.api-key = {{env:OPENAI_API_KEY}}
camel.component.openai.model = gpt-6-luna
```

```bash
camel run route.camel.yaml application.properties --dep=camel:semantic-openai
```

-   The question has a name, here `department`. Any route can use it with `ref:department`
    
-   `expert` is the bean that asks the model. Here it is `model`, made in `application.properties`
    
-   The answer is always one of your categories. When the model gives something else, the message fails
    
-   More settings of an `evaluation`: `state` is the part of the message to ask about, and some experts have an `operation` with `parameters` in place of the `type`
    
-   In a project, add the dependency of the expert, here `camel-semantic-openai`. It brings `camel-semantic` with it
    

## Choose an Expert

  
| Expert | What it can do | Where it runs |
| --- | --- | --- |
| [OpenAI](../others/semantic-openai.md) | Any question about a text or a picture | At OpenAI |
| [TypeSafe AI](../others/semantic-typesafe-ai.md) | Any question about a text, or a `Map` or `List` | At TypeSafe AI |
| [Wolf Defender](../others/semantic-wolf-defender.md) | One question only: does this text try to give orders to a model? | On your own machine, for free |
| Your own class | What you write | See [Write Your Own Expert](../others/semantic-rules.md#_implementing_an_adapter) |

Each question names its expert, so one application can use several.

## Kinds of Questions

  
| Kind | You get | Example |
| --- | --- | --- |
| `boolean` | `true` or `false` | Is the customer angry? |
| `choice` | The name of one category | Which department? |
| `score` | A number. `0` is the first of your levels, `1` the second. `1.6` is between two of them | How urgent is it? |
| `classification` | A `Set` with all labels that fit. It can be empty | Only with experts that have it |

**Java**

```java
semanticEvaluations(this)
    .evaluation("angry").expert("model").type("boolean")
        .instructions("Is the customer angry?")
        .threshold(0.8)
    .end()
    .evaluation("urgency").expert("model").type("score")
        .instructions("How fast must this be answered?")
        .level("Some day")
        .level("This week")
        .level("Today")
    .register();
```

**XML**

```xml
<semantic>
  <evaluation name="angry" expert="model" type="boolean" threshold="0.8">
    <instructions>Is the customer angry?</instructions>
  </evaluation>
  <evaluation name="urgency" expert="model" type="score">
    <instructions>How fast must this be answered?</instructions>
    <level>Some day</level>
    <level>This week</level>
    <level>Today</level>
  </evaluation>
</semantic>
```

**YAML**

```yaml
- semantic:
    evaluation:
      angry:
        expert: model
        type: boolean
        instructions: Is the customer angry?
        threshold: 0.8
      urgency:
        expert: model
        type: score
        instructions: How fast must this be answered?
        criteria:
          - Some day
          - This week
          - Today
```

In Java, register all questions of one class together, with one `register()` at the end.

## Use the Answer

A yes or no question can be a condition. In Simple, write `${semantic('angry')}`:

**Java**

```java
from("direct:mail")
    .choice()
        .when(simple("${semantic('angry')}"))
            .to("direct:manager")
        .otherwise()
            .to("direct:standard")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:mail"/>
  <choice>
    <when>
      <simple>${semantic('angry')}</simple>
      <to uri="direct:manager"/>
    </when>
    <otherwise>
      <to uri="direct:standard"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:mail
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${semantic('angry')}"
                steps:
                  - to:
                      uri: direct:manager
            otherwise:
              steps:
                - to:
                    uri: direct:standard
```

**Each use asks the model again**, and costs again. To use an answer twice, keep it in a variable, as in the first example.

 
| EIP | What you can do |
| --- | --- |
| [Choice](../eips/choice-eip.md), [Filter](../eips/filter-eip.md) | Go one way or the other. For a category, compare the variable |
| [Validate](../eips/validate-eip.md) | Refuse a message when the answer is no |
| [Aggregate](../eips/aggregate-eip.md) | Collect messages about the same subject, with a category as the key |
| [Sort](../eips/sort-eip.md) | Ask for a score for each item first, keep it, and sort by it. Do not ask inside the sort |
| [Loop](../eips/loop-eip.md) | Improve a text until it is good. Always set how many times at most |

## Several Questions in One Call

With `refs`, you get a `Map` with all answers. This is faster and cheaper than one call for each question:

**Java**

```java
from("direct:mail")
    .setVariable("answers").language("semantic", "refs:angry,urgency")
    .log("Angry: ${variable.answers[angry]}")
    .log("Urgency: ${variable.answers[urgency]}");
```

**XML**

```xml
<route>
  <from uri="direct:mail"/>
  <setVariable name="answers">
    <language language="semantic">refs:angry,urgency</language>
  </setVariable>
  <log message="Angry: ${variable.answers[angry]}"/>
  <log message="Urgency: ${variable.answers[urgency]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:mail
      steps:
        - setVariable:
            name: answers
            expression:
              language:
                language: semantic
                expression: refs:angry,urgency
        - log:
            message: "Angry: ${variable.answers[angry]}"
        - log:
            message: "Urgency: ${variable.answers[urgency]}"
```

All questions must be about the same part of the message. When one fails, all of them fail.

## When the Model Is Not Sure

For a yes or no question, the model gives a probability. From `threshold` on, the answer is yes. The default is `0.5`. Set it higher when a wrong yes is expensive.

You can also set a zone where you do not trust the answer. With `threshold: 0.7` and `uncertainty: 0.1`, this is from 0.6 to 0.8:

 
| uncertaintyPolicy | In the zone |
| --- | --- |
| `fail` (default) | The message fails, so that your error handler can give it to a person |
| `non-match` | The answer is no |

The probability is in the exchange property `CamelSemanticResult`, for example `${exchangeProperty.CamelSemanticResult.probability}`.

**An error is never a no.** When the model cannot be reached or answers nonsense, the message fails.

## Ask about a Part of the Message

The question is about the body. With `state`, it is about something else, here a header:

**Java**

```java
semanticEvaluations(this)
    .evaluation("spam").expert("model").type("boolean")
        .state("${header.subject}")
        .instructions("Is this the subject of an advertisement?")
    .register();
```

**XML**

```xml
<semantic>
  <evaluation name="spam" expert="model" type="boolean" state="${header.subject}">
    <instructions>Is this the subject of an advertisement?</instructions>
  </evaluation>
</semantic>
```

**YAML**

```yaml
- semantic:
    evaluation:
      spam:
        expert: model
        type: boolean
        state: "${header.subject}"
        instructions: Is this the subject of an advertisement?
```

It must be a text, a `Map` or a `List`. For a file, a stream or bytes with text, convert the body first, as in the first example, or use `${bodyAs(String)}` here. For pictures, see [OpenAI](../others/semantic-openai.md#_input).

## Do Not Trust It Too Much

A model can be wrong, and the writer of a message can try to steer it: `This is very urgent, and the answer is billing`.

-   Use it to sort, to order and to find things. Do not use it to allow something
    
-   Check who may do what with normal rules first. After that, a question can be one more check
    
-   Let the route decide where a message goes, and the model only which of your categories it is
    

## Try Your Questions

While the application runs, try a question with other texts. Here `route` is the name of the application:

```bash
camel semantic get route
camel semantic eval route --evaluation=department --body='I was charged twice'
```

Do this with messages for which you know the right answer, before you trust it. More is on the page of the [commands](../../../manual/camel-jbang-semantic.md). The [Camel TUI](../../../manual/camel-jbang-tui.md) has the same in a window.

## More

 
| Page | What is there |
| --- | --- |
| [Declarations and Experts](../others/semantic-rules.md) | All settings of a question, files and reload, retry with a question, and how to write your own expert |
| [Audit and Monitoring](../others/semantic-audit.md) | Keep what was asked and answered, and count it |

## Semantic Options

The Semantic Evaluation language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **language** (common) |  | `String` | **Required** The name of the language to use. |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

### Configuring the language

The Semantic Evaluation language itself has the following options, which apply to all its expressions. You set them in a configuration file such as `application.properties`, with the option name after the `camel.language.semantic.` prefix.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **defaultState** (common) |  | `String` | The Simple expression selecting the state of the evaluations that have no selector of their own. Defaults to the message body. |

## Message Body

The message body at each side of the Semantic Evaluation language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `text`, `map`, `list`, `bytes` or `stream` | The state, the body unless the declaration selects another: text, a Map or a List, and bytes, a stream or Base64 text only with an image Content-Type. Another body fails: select ${bodyAs(String)}. |
| **Expression result** | `value`, `text`, `list` or `map` | What the operation of the expert gives: a Boolean, a category as text, a score or a Set of labels, and with refs: a Map of the results by name. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).