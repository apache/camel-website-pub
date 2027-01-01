# Predicates

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A _predicate_ is a question about a message, with the answer yes or no. [Choice](../components/4.22.x/eips/choice-eip.md) uses predicates to pick a branch, and [Filter](../components/4.22.x/eips/filter-eip.md) to drop messages. A predicate is written in the same languages as an [expression](expression.md).

## Example

The header `type` decides where the order goes:

**Java**

```java
from("jms:queue:order")
   .choice()
      .when(header("type").isEqualTo("widget")).to("bean:widgetOrder")
      .when(header("type").isEqualTo("wombat")).to("bean:wombatOrder")
   .otherwise()
      .to("bean:miscOrder")
   .end();
```

**XML**

```xml
<route>
    <from uri="jms:queue:order"/>
    <choice>
        <when>
            <simple>${header.type} == 'widget'</simple>
            <to uri="bean:widgetOrder"/>
        </when>
        <when>
            <simple>${header.type} == 'wombat'</simple>
            <to uri="bean:wombatOrder"/>
        </when>
        <otherwise>
            <to uri="bean:miscOrder"/>
        </otherwise>
    </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:order
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.type} == 'widget'"
                steps:
                  - to:
                      uri: bean:widgetOrder
              - expression:
                  simple:
                    expression: "${header.type} == 'wombat'"
                steps:
                  - to:
                      uri: bean:wombatOrder
            otherwise:
              steps:
                - to:
                    uri: bean:miscOrder
```

In XML and YAML, and also in Java if you like, conditions are mostly written with [Simple](../components/4.22.x/languages/simple-operators.md):

 
| Condition | Is true when |
| --- | --- |
| `${header.type} == 'gold'` | The header is `gold` |
| `${header.count} > 100` | The number is larger than 100 |
| `${body} contains 'error'` | The body has this text in it |
| `${header.region} in 'EU,US'` | The header is one of the values |
| `${header.region} != null` | There is such a header |
| `${header.type} == 'gold' && ${header.count} > 100` | Both are true. Use `||` for _or_. In XML, write `&amp;&amp;` instead of `&&`. |

## Missing values, text and numbers

Values from outside, such as HTTP query parameters, are often text. Camel compares them as numbers when both sides look like a number:

    
| Condition | `10` as text | `10` as number | `abc` | No such header |
| --- | --- | --- | --- | --- |
| `${header.count} > 5` | true | true | **true** | false |
| `${header.count} < 5` | false | false | false | false |
| `${header.count} == 10` | true | true | false | false |
| `${header.count} != 5` | true | true | true | **true** |

Two of them can surprise you:

-   A text that is not a number is compared as text, and `abc` comes after `5`. Check a value from outside before you compare it, for example with [Validate](../components/4.22.x/eips/validate-eip.md) and this condition:
    
    ```text
    ${header.count} regex '[0-9]+'
    ```
    
-   `!=` is true when there is no such header. To ask for another value, add `${header.count} != null &&` before it.
    

## Using an expression as a predicate

A `when` or a `filter` also takes an expression whose value is not `true` or `false`, such as `${header.approved}`. Camel then decides like this:

 
| Value | Result |
| --- | --- |
| No value (`null`) | false |
| A text that is empty, has only spaces, or is `false` | false |
| Any other text, also `no` and `0` | **true** |
| An empty list or set, or an empty XML node list | false |
| Any other object, also the number `0`, an empty `Map` and an empty array | **true** |

Some languages have their own rules, such as [XPath](../components/4.22.x/languages/xpath-language.md), which evaluates the expression as an XPath boolean.

## Asking for the opposite

In Simple, most operators have an opposite, such as `!=`, `!contains`, `!in` and `!regex`. In Java, there is `not`, from `org.apache.camel.builder.PredicateBuilder`:

**Java**

```java
from("direct:start")
    .choice()
        .when(not(header("username").regex("goofy|pluto"))).to("mock:people")
        .otherwise().to("mock:animals")
    .end();
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <choice>
        <when>
            <simple>${header.username} !regex 'goofy|pluto'</simple>
            <to uri="mock:people"/>
        </when>
        <otherwise>
            <to uri="mock:animals"/>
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
                  simple:
                    expression: "${header.username} !regex 'goofy|pluto'"
                steps:
                  - to:
                      uri: mock:people
            otherwise:
              steps:
                - to:
                    uri: mock:animals
```

## A condition in a bean

When a condition needs more than one line, write a Java method that returns a `boolean`. You can test it without Camel, and use it in every DSL. Use `Integer` and not `int` for a header that can be missing:

_Java-only: a bean with a condition_

```java
@BindToRegistry("orderRules")
public class OrderRules {

    public boolean isUrgent(@Header("type") String type, @Header("count") Integer count) {
        return "gold".equals(type) || (count != null && count > 100);
    }
}
```

**Java**

```java
from("direct:start")
    .filter(method("orderRules", "isUrgent"))
        .to("direct:urgent")
    .end();
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <filter>
        <method ref="orderRules" method="isUrgent"/>
        <to uri="direct:urgent"/>
    </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - filter:
            expression:
              method:
                ref: orderRules
                method: isUrgent
            steps:
              - to:
                  uri: direct:urgent
```

## Predicates in Java

In Java, you can give a predicate a name, and build others from it. The route is then easy to read. `and` and `or` come from `PredicateBuilder`, and can combine different languages:

_Java-only: predicates with a name_

```java
import static org.apache.camel.builder.PredicateBuilder.and;
import static org.apache.camel.builder.PredicateBuilder.or;

// in the configure method of the RouteBuilder
Predicate known = header("username").isNotNull();
Predicate admin = and(known, header("role").isEqualTo("admin"));
Predicate support = and(known, or(header("role").isEqualTo("support"), jq(".ticket != null")));

from("direct:start")
    .choice()
        .when(admin)
            .to("direct:admin")
        .when(support)
            .to("direct:support")
        .when(known)
            .to("direct:user")
        .otherwise()
            .to("direct:guest")
    .end();
```

`PredicateBuilder` has more methods, such as `not`, `in`, `isNull`, `startsWith` and `regex`, see the [Javadoc](https://www.javadoc.io/doc/org.apache.camel/camel-support/latest/org/apache/camel/support/builder/PredicateBuilder.html).

For a flag that is known when the route is built, use `PredicateBuilder.constant(boolean)`:

```java
Predicate audit = PredicateBuilder.constant(Boolean.getBoolean("audit.enabled"));
```

> **Warning**
> Do not store a `Predicate` object in a header or a variable, and use that as a condition later. The object is not `null`, so this condition is always `true`. Store the result:
>
> ```java
> Predicate gold = header("type").isEqualTo("gold");
>
> from("direct:start")
>     .process(e -> e.getMessage().setHeader("gold", gold.matches(e)))
>     .to("direct:next");
> ```

## The Predicate interface

A predicate is a [`org.apache.camel.Predicate`](https://www.javadoc.io/doc/org.apache.camel/camel-api/latest/org/apache/camel/Predicate.html) with one method, `boolean matches(Exchange exchange)`. In Java, a lambda is enough for a short condition:

```java
from("direct:start")
    .filter(e -> e.getMessage().getBody(String.class).length() > 100)
        .to("direct:long")
    .end();
```