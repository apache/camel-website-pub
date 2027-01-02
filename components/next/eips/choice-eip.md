# Choice

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Sends each message down one of several branches, like `if`, `else if` and `else` in Java. The conditions are checked from the top, and the first one that is true wins.

![A new order goes through a router, which sends it to the widget inventory or to the gadget inventory](_images/eip/ContentBasedRouter.gif)

It is the [Content-Based Router](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ContentBasedRouter.html) from the [EIP patterns](enterprise-integration-patterns.md).

## Example

Orders from Denmark and from Germany go to their own endpoint, and all others to `direct:world`. At the end, every order goes to `direct:audit`:

**Java**

```java
from("direct:order")
    .choice()
        .when(simple("${header.country} == 'DK'"))
            .to("direct:denmark")
        .when(simple("${header.country} == 'DE'"))
            .to("direct:germany")
        .otherwise()
            .to("direct:world")
    .end()
    .to("direct:audit");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <choice>
    <when>
      <simple>${header.country} == 'DK'</simple>
      <to uri="direct:denmark"/>
    </when>
    <when>
      <simple>${header.country} == 'DE'</simple>
      <to uri="direct:germany"/>
    </when>
    <otherwise>
      <to uri="direct:world"/>
    </otherwise>
  </choice>
  <to uri="direct:audit"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.country} == 'DK'"
                steps:
                  - to:
                      uri: direct:denmark
              - expression:
                  simple:
                    expression: "${header.country} == 'DE'"
                steps:
                  - to:
                      uri: direct:germany
            otherwise:
              steps:
                - to:
                    uri: direct:world
        - to:
            uri: direct:audit
```

The route above, drawn by Camel:

![Diagram: from direct:order to a choice with three branches, for Denmark, for Germany, and otherwise for the world, and then all of them to direct:audit](_images/eip/route-choice.png)

-   Only one branch runs, also when more than one condition is true. So put the special cases first.
    
-   Without `otherwise`, a message that matches nothing skips the Choice, and goes on after it.
    
-   A branch can have many steps. When it gets long, move it to a route of its own, and call it with [Direct](../direct-component.md).
    

A condition is a [predicate](../../../manual/predicate.md), in [Simple](../languages/simple-language.md) or any other language, such as [jq](../languages/jq-language.md) for a JSON body.

## Which Router?

Choice is the most used [Message Router](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessageRouter.html). These are the others:

 
| What decides | EIP |
| --- | --- |
| Conditions, checked in order until one is true | Choice |
| One value, such as a country code, with an endpoint for each value | [Switch](switch-eip.md) |
| One condition: the message goes on, or it stops | [Filter](filter-eip.md) |
| An endpoint URI with a value of the message in it | [To D](toD-eip.md) |
| An expression that gives a list of endpoints, and all of them get the message | [Recipient List](recipientList-eip.md) |
| An expression that gives a list of endpoints, one after the other | [Routing Slip](routingSlip-eip.md) |
| Your own code, asked again after each step for the next endpoint | [Dynamic Router](dynamicRouter-eip.md) |

## End of a Choice in Java

In XML and YAML, you see where a Choice ends. In Java, `.end()` closes the whole Choice, and not only the current branch. Without it, the next step is a part of the last branch:

_Java-only: the audit is a part of otherwise, as end() is missing_

```java
from("direct:order")
    .choice()
        .when(simple("${header.country} == 'DK'"))
            .to("direct:denmark")
        .otherwise()
            .to("direct:world")
            .to("direct:audit"); // not called for Denmark
```

### When the Compiler Does Not Accept otherwise

After some steps, the Java compiler does not know any more that it is in a Choice, and `.when()` and `.otherwise()` do not compile. Call `.endChoice()` after these steps to go back to the Choice:

_Java-only: endChoice() goes back to the Choice_

```java
from("direct:order")
    .choice()
        .when(simple("${header.country} == 'DK'"))
            .split(body())
                .to("direct:line")
            .endChoice()
        .otherwise()
            .setHeader("region").simple("${header.country}-1")
            .to("direct:world")
    .end();
```

You need it after:

-   EIPs with steps of their own, such as [Split](split-eip.md), [Multicast](multicast-eip.md), [Load Balance](loadBalance-eip.md), [Filter](filter-eip.md) and [Do Try](doTry-eip.md). When there are more steps in the branch after it, use `.end()` first, and `.endChoice()` at the end of the branch.
    
-   Steps that you write in two calls, such as `.marshal().json()` and `.setHeader("region").simple(...)`
    

A route of its own for the branch, called with [Direct](../direct-component.md), always works, and is often easier to read.

### A Choice in a Choice

End the inner Choice with `.end().endChoice()`:

_Java-only: a nested Choice ends with end().endChoice()_

```java
from("direct:order")
    .choice()
        .when(simple("${header.amount} > 100"))
            .choice()
                .when(simple("${header.vip} == true"))
                    .to("direct:vip")
                .otherwise()
                    .to("direct:big")
            .end().endChoice()
        .otherwise()
            .to("direct:small")
    .end()
    .to("direct:audit");
```

> **Note**
> Before Camel 4.10.4 and 4.12, `.endChoice()` was enough. See the [upgrade guide](../../../manual/camel-4x-upgrade-guide-4_12.md).

[Wire Tap](wireTap-eip.md), [Recipient List](recipientList-eip.md), [Routing Slip](routingSlip-eip.md) and [Dynamic Router](dynamicRouter-eip.md) have an `.end()` of their own. In a branch, this ends only that EIP. To end the Choice, you need another one:

_Java-only: the first end() is for the Wire Tap_

```java
from("direct:order")
    .choice()
        .when(simple("${header.country} == 'DK'"))
            .wireTap("direct:tap").end() // ends the Wire Tap
    .end()                               // ends the Choice
    .to("direct:audit");
```

## Choosing at the Start

With `precondition`, Camel checks the conditions only once, when the route starts, and leaves out all other branches. Use this to turn a part of a route on with a [property](../../../manual/using-propertyplaceholder.md), or with a parameter of a [route template](../../../manual/route-template.md):

**Java**

```java
from("direct:order")
    .choice().precondition()
        .when(simple("{{?useKafka}}"))
            .to("kafka:orders")
        .otherwise()
            .to("jms:queue:orders")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <choice precondition="true">
    <when>
      <simple>{{?useKafka}}</simple>
      <to uri="kafka:orders"/>
    </when>
    <otherwise>
      <to uri="jms:queue:orders"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - choice:
            precondition: true
            when:
              - expression:
                  simple:
                    expression: "{{?useKafka}}"
                steps:
                  - to:
                      uri: kafka:orders
            otherwise:
              steps:
                - to:
                    uri: jms:queue:orders
```

The property must be `true` or `false`. The question mark in `{{?useKafka}}` means that it is optional: when it is not set, the condition is false. As there is no message yet, the conditions cannot use the body or headers.

## Options

The Choice eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **when** | The when clauses (predicates) to evaluate. The first when clause that matches determines which route branch to follow. |  | List |
| **otherwise** | The otherwise clause to execute when none of the when predicates matched. |  | OtherwiseDefinition |
| **precondition** | If enabled then the choice is evaluated at route initialization time (precondition). Only when predicates with property placeholders or simple expressions using only property placeholders are supported. | false | Boolean |

## Message Body

The message body at each side of the Choice EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what its steps end with | What the steps of the branch that ran end with; the body as it was when no branch ran. |
| **Steps** | `unchanged` | Each branch starts with the body the choice got. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).