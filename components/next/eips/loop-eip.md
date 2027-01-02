# Loop

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Loop EIP runs some steps several times for the same message.

 
| Mode | How it runs |
| --- | --- |
| Default | A fixed number of times. Each round starts with the result of the round before. |
| `copy` | A fixed number of times. Each round starts with the original message. |
| `doWhile` | As long as a predicate is `true`. It is checked before each round, so there can be no round at all. |

-   To process each element of a list, use [Split](split-eip.md). It can also run in parallel, and collects the results.
    
-   To try again when something fails, use the [redelivery of the error handler](../../../manual/error-handler.md).
    

## Looping a Number of Times

This route sends the message to `mock:result` 8 times:

**Java**

```java
from("direct:a")
    .loop(8)
        .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:a"/>
  <loop>
    <constant>8</constant>
    <to uri="mock:result"/>
  </loop>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - loop:
            expression:
              constant:
                expression: "8"
            steps:
              - to:
                  uri: mock:result
```

The number of rounds can come from a property: `loop().constant("{{device.count}}")` in Java, and `{{device.count}}` as the `constant` in XML and YAML. The placeholder is resolved when the route is created.

It can also come from the message, with any [language](../languages/index.md). Here, it is in a header:

**Java**

```java
from("direct:b")
    .loop(header("loop"))
        .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:b"/>
  <loop>
    <header>loop</header>
    <to uri="mock:result"/>
  </loop>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:b
      steps:
        - loop:
            expression:
              header:
                expression: loop
            steps:
              - to:
                  uri: mock:result
```

Or in the attribute `times` of an XML document:

**Java**

```java
from("direct:c")
    .loop(xpath("/hello/@times"))
        .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:c"/>
    <loop>
        <xpath>/hello/@times</xpath>
        <to uri="mock:result"/>
    </loop>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:c
      steps:
        - loop:
            expression:
              xpath:
                expression: /hello/@times
            steps:
              - to:
                  uri: mock:result
```

The result of the expression must be a whole number, otherwise the exchange fails. With 0 or a negative number, there is no round.

> **Note**
> Loop is not made for a very high number of rounds. Stay below 10,000.

## Which Round Is It?

In the loop, the exchange property `CamelLoopIndex` has the number of the round. The first one is 0. `CamelLoopSize` has the number of all rounds. A `doWhile` loop has no size, as nobody knows it before the end.

In Simple, these are `${exchangeProperty.CamelLoopIndex}` and `${exchangeProperty.CamelLoopSize}`.

## Copy Mode

This route adds a B to the text in each round. With `copy`, `mock:loop` gets `AB` three times when the message is `A`:

**Java**

```java
from("direct:start")
    .loop(3).copy()
        .setBody(simple("${body}B"))
        .to("mock:loop")
    .end() // end loop
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <!-- enable copy mode for loop eip -->
  <loop copy="true">
    <constant>3</constant>
    <setBody>
      <simple>${body}B</simple>
    </setBody>
    <to uri="mock:loop"/>
  </loop>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - loop:
            copy: true
            expression:
              constant:
                expression: "3"
            steps:
              - setBody:
                  expression:
                    simple:
                      expression: "${body}B"
              - to:
                  uri: mock:loop
        - to:
            uri: mock:result
```

Without `copy`, it gets `AB`, `ABB` and `ABBB`.

The route above, drawn by Camel:

![Diagram: from direct:start to a loop of 3 with a transform and mock:loop in it, and then to mock:result](_images/eip/route-loop.png)

## Collecting the Results

After the loop, the message is the one of the last round. To keep something of each round, add it to a [variable](../../../manual/variables.md). This route ends with the body `page 0;page 1;page 2;`:

**Java**

```java
from("direct:start")
    .setVariable("all", constant(""))
    .loop(3)
        .setBody(simple("page ${exchangeProperty.CamelLoopIndex}"))
        .setVariable("all", simple("${variable.all}${body};"))
    .end()
    .setBody(variable("all"))
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <setVariable name="all">
        <constant></constant>
    </setVariable>
    <loop>
        <constant>3</constant>
        <setBody>
            <simple>page ${exchangeProperty.CamelLoopIndex}</simple>
        </setBody>
        <setVariable name="all">
            <simple>${variable.all}${body};</simple>
        </setVariable>
    </loop>
    <setBody>
        <variable>all</variable>
    </setBody>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setVariable:
            name: all
            expression:
              constant:
                expression: ""
        - loop:
            expression:
              constant:
                expression: "3"
            steps:
              - setBody:
                  expression:
                    simple:
                      expression: "page ${exchangeProperty.CamelLoopIndex}"
              - setVariable:
                  name: all
                  expression:
                    simple:
                      expression: "${variable.all}${body};"
        - setBody:
            expression:
              variable:
                expression: all
        - to:
            uri: mock:result
```

This works in the default mode only: in copy mode, each round also starts with the original variables.

When you know the rounds before the start, a [Split](split-eip.md) with an aggregation strategy does it for you. In Java, this gives a list with the result of each number from 1 to 3:

_Java-only: a split over a range of numbers_

```java
from("direct:start")
    .split(simple("${range(1,4)}"), AggregationStrategies.groupedBody())
        .setBody(simple("page ${body}"))
    .end()
    .to("mock:result");
```

## Looping While Something Is True

This route loops while the text has five or fewer characters. In Java, use `loopDoWhile`:

**Java**

```java
from("direct:start")
    .loopDoWhile(simple("${body.length} <= 5"))
        .to("mock:loop")
        .setBody(simple("${body}A"))
    .end() // end loop
    .to("mock:result");
```

**XML**

Notice that the while loop is turned on using the `doWhile` attribute.

```xml
<route>
  <from uri="direct:start"/>
  <loop doWhile="true">
    <simple>${body.length} &lt;= 5</simple>
    <to uri="mock:loop"/>
    <setBody>
      <simple>${body}A</simple>
    </setBody>
  </loop>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - loop:
            doWhile: true
            expression:
              simple:
                expression: "${body.length} <= 5"
            steps:
              - to:
                  uri: mock:loop
              - setBody:
                  expression:
                    simple:
                      expression: "${body}A"
        - to:
            uri: mock:result
```

Despite the name, it is a `while` loop as in Java, and not `do ... while`: when the predicate is `false` at the start, the steps do not run.

> **Warning**
> A loop with a predicate that is always `true` never ends. Make sure that a step in the loop changes the result.

### Running the body once before the predicate is checked

To run a step at least once, like a `do ... while` loop, call it once before the loop, and again at the end of the loop body.

In the example below, `direct:fetchPage` fetches a page of data and sets the `morePages` header. The first page is always fetched, and the next pages are fetched while the header is `true`.

**Java**

```java
from("direct:start")
    .to("direct:fetchPage") // always runs once
    .loopDoWhile(simple("${header.morePages}"))
        .to("direct:fetchPage") // runs again while there are more pages
    .end() // end loop
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="direct:fetchPage"/>
  <loop doWhile="true">
    <simple>${header.morePages}</simple>
    <to uri="direct:fetchPage"/>
  </loop>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: direct:fetchPage
        - loop:
            doWhile: true
            expression:
              simple:
                expression: "${header.morePages}"
            steps:
              - to:
                  uri: direct:fetchPage
        - to:
            uri: mock:result
```

## Options

The Loop eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression that determines the number of times to loop. The result is converted to an integer. |  | ExpressionDefinition |
| **copy** | If enabled, a copy of the input Exchange is used for each iteration. That means each iteration will start from a copy of the same message. | false | Boolean |
| **doWhile** | Enables the while loop that loops until the predicate evaluates to false or null. | false | Boolean |
| **breakOnShutdown** | If enabled, the loop will not iterate until it reaches the end when Camel is shut down. | false | Boolean |
| **onPrepare** | Uses a processor when preparing the exchange for each loop iteration. This can be used to deep-clone messages, or any custom logic needed before the looping executes. |  | Processor |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the Loop EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what its steps end with | What the last iteration ends with. |
| **Steps** | `unchanged` | The first iteration starts with the body; each next one with what the last ended with, or with the body again with copy. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Loop eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelLoopIndex** | Index of the current iteration (0 based). |  | int |
| **CamelLoopSize** | Total number of loops. This is not available if running the loop in while loop mode. |  | int |