# Loop

The Loop EIP allows for processing a message a number of times, possibly in a different way for each iteration.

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

## Looping modes

The Loop EIP can run in three modes: default, copy, or while mode.

In default mode the Loop EIP uses the same `Exchange` instance throughout the looping. So the result from the previous iteration will be used for the next iteration.

In the copy mode, then the Loop EIP uses a copy of the original `Exchange` in each iteration. So the result from the previous iteration will **not** be used for the next iteration.

In the while mode, then the Loop EIP will keep looping until the expression evaluates to `false` or `null`. The predicate is evaluated before every iteration, also before the first one. So if the predicate is `false` from the start, the loop body does not run at all.

> **Note**
> The Loop EIP is not intended to be looping a very high number. So keep the number of loops to a reasonable number such as 10000 or less. A very high number can degrade performance.

## Example

The following example shows how to take a request from the `direct:x` endpoint, then send the message repetitively to `mock:result`.

The number of times the message is sent is either passed as an argument to `loop`, or determined at runtime by evaluating an expression.

The [Expression](../../../manual/expression.md) **must** evaluate to an `int`, otherwise a `RuntimeCamelException` is thrown.

Pass loop count as an argument:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:a")
    .loop(8)
        .to("mock:result");
```

```xml
<route>
  <from uri="direct:a"/>
  <loop>
    <constant>8</constant>
    <to uri="mock:result"/>
  </loop>
</route>
```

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

The number of iterations can come from a property placeholder: `loop().constant("{{device.count}}")` in Java, and `{{device.count}}` as the `constant` in XML and YAML. The placeholder is resolved when the route is created. `loop(int)` takes a Java `int`, so it cannot take a placeholder.

You can also use a Camel language such as `header` that provides information how many times to loop:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:b")
    .loop(header("loop"))
        .to("mock:result");
```

```xml
<route>
  <from uri="direct:b"/>
  <loop>
    <header>loop</header>
    <to uri="mock:result"/>
  </loop>
</route>
```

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

If you work with XML then you can use [XPath](../languages/xpath-language.md) language:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:c")
    .loop(xpath("/hello/@times"))
        .to("mock:result");
```

```xml
<route>
    <from uri="direct:c"/>
    <loop>
        <xpath>/hello/@times</xpath>
        <to uri="mock:result"/>
    </loop>
</route>
```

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

## Using copy mode

Now suppose we send a message to direct:start endpoint containing the letter A. The output of processing this route will be that, each mock:loop endpoint will receive AB as the message.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    // instruct loop to use copy mode, which mean it will use a copy of the input exchange
    // for each loop iteration, instead of keep using the same exchange all over
    .loop(3).copy()
        .transform(body().append("B"))
        .to("mock:loop")
    .end() // end loop
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <!-- enable copy mode for loop eip -->
  <loop copy="true">
    <constant>3</constant>
    <transform>
      <simple>${body}B</simple>
    </transform>
    <to uri="mock:loop"/>
  </loop>
  <to uri="mock:result"/>
</route>
```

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
              - transform:
                  expression:
                    simple:
                      expression: "${body}B"
              - to:
                  uri: mock:loop
        - to:
            uri: mock:result
```

The route above, drawn by Camel:

![Diagram: from direct:start to a loop of 3 with a transform and mock:loop in it, and then to mock:result](_images/eip/route-loop.png)

However, if we do **not** enable copy mode, then mock:loop will receive `_"AB"_`, `_"ABB"_`, `_"ABBB"_`, etc. messages.

## Collecting the result of each iteration

The Loop EIP does not collect the messages of its iterations. Each iteration continues with the message that the previous one left (or a copy of the input message in copy mode), and after the loop the message is the one of the last iteration. To keep a result of each iteration, use the default mode (not copy mode), add the result to a list in a variable in the loop body (for example with a processor after a `pollEnrich`), and set the body from that variable after the loop. A Multicast around the Loop does not help, as the whole Loop is one output of the Multicast.

## Looping using while

The loop can act like a while loop that loops until the expression evaluates to `false` or `null`. Despite the name `loopDoWhile`, it works like a Java `while` loop, not a `do …​ while` loop: the predicate is evaluated before every iteration, so the loop can run zero times.

For example, the route below loops while the length of the message body is five or fewer characters. Notice that the DSL uses `loopDoWhile`.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .loopDoWhile(simple("${body.length} <= 5"))
        .to("mock:loop")
        .transform(body().append("A"))
    .end() // end loop
    .to("mock:result");
```

Notice that the while loop is turned on using the `doWhile` attribute.

```xml
<route>
  <from uri="direct:start"/>
  <loop doWhile="true">
    <simple>${body.length} &lt;= 5</simple>
    <to uri="mock:loop"/>
    <transform>
      <simple>A${body}</simple>
    </transform>
  </loop>
  <to uri="mock:result"/>
</route>
```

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
              - transform:
                  expression:
                    simple:
                      expression: "A${body}"
        - to:
            uri: mock:result
```

### Running the body once before the predicate is checked

To run a step at least once, like a `do …​ while` loop, call it once before the loop, and again at the end of the loop body.

In the example below, `direct:fetchPage` fetches a page of data and sets the `morePages` header. The first page is always fetched, and the next pages are fetched while the header is `true`.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("direct:fetchPage") // always runs once
    .loopDoWhile(simple("${header.morePages}"))
        .to("direct:fetchPage") // runs again while there are more pages
    .end() // end loop
    .to("mock:result");
```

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