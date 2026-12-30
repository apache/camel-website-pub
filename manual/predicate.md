# Predicates

[Expressions](expression.md) and Predicates are used to create the various [Enterprise Integration Patterns](../components/4.22.x/eips/enterprise-integration-patterns.md) in the [DSL](dsl.md) like with the [Content Based Router](../components/4.22.x/eips/choice-eip.md) EIP, or [Recipient List](../components/4.22.x/eips/recipientList-eip.md) EIP.

To support dynamic rules Camel supports pluggable [Predicate](https://www.javadoc.io/doc/org.apache.camel/camel-api/latest/org/apache/camel/Predicate.html) strategies using a variety of different [Languages](../components/4.22.x/languages/index.md).

> **Note**
> The [Simple](../components/4.22.x/languages/simple-language.md) language is often used as predicates and expressions with the Camel EIPs.

## Predicate API

The API for a Camel Predicate is defined in the `org.apache.camel.Predicate` interface as shown:

```java
public interface Predicate {

    /**
     * Evaluates the predicate on the message exchange and returns true if this
     * exchange matches the predicate
     *
     * @param exchange the message exchange
     * @return true if the predicate matches
     */
    boolean matches(Exchange exchange);

}
```

A `Predicate` is being evaluated to a boolean value so the result is either `true` or `false`. This makes predicates so powerful as it is often used to control the routing of message in which path they should be routed.

A simple example is to route an [Exchange](exchange.md) based on a header value with the [Content Based Router](../components/4.22.x/eips/choice-eip.md) EIP:

-   Java
    
-   XML
    
-   YAML
    

```java
from("jms:queue:order")
   .choice()
      .when(header("type").isEqualTo("widget")).to("bean:widgetOrder")
      .when(header("type").isEqualTo("wombat")).to("bean:wombatOrder")
   .otherwise()
      .to("bean:miscOrder")
   .end();
```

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

In the route above the [Predicate](#) is the `header("type").isEqualTo("widget")` as it is constructed as an [Expression](expression.md) that is evaluated as a [Predicate](#). To do this the various _Builder classes_ help us here to create a nice and fluent syntax. `isEqualTo` is a builder method that returns a [Predicate](#) based on the input.

Sometimes the fluent builders can get long, and a bit complex to read, then you can just define your predicate outside the route and then just refer to the predicate in the route:

```java
Predicate isWidget = header("type").isEqualTo("widget");
Predicate isWombat = header("type").isEqualTo("wombat");
```

And then you can refer to it in the route as:

_Java-only: using a predicate variable in a route_

```java
from("jms:queue:order")
   .choice()
      .when(isWidget).to("bean:widgetOrder")
      .when(isWombat).to("bean:wombatOrder")
   .otherwise()
      .to("bean:miscOrder")
   .end();
```

## Using an expression as a predicate

Many places that need a predicate, such as `when` in a [Content Based Router](../components/4.22.x/eips/choice-eip.md) or a [Filter](../components/4.22.x/eips/filter-eip.md), also accept an expression whose value is not a boolean. Examples are the [Header](../components/4.22.x/languages/header-language.md) language, or a Simple expression without an operator, such as `${header.approved}`. Camel then turns the value into `true` or `false`:

-   a `Boolean` is used as is;
    
-   a `String` is `false` when it is empty, blank or `false` (ignoring case), and `true` otherwise, so also `"no"` and `"0"` are `true`;
    
-   a `Collection` is `true` when it is not empty;
    
-   an XML `NodeList` is `true` when it is not empty;
    
-   any other value is `true` when it is not `null`. A number is `true`, also `0`, and so is an empty `Map`.
    

Some languages have their own rules, such as [XPath](../components/4.22.x/languages/xpath-language.md), which evaluates the expression as an XPath boolean.

A `Predicate` object that you store in a header or variable is not evaluated by these rules: it is a value that is not `null`, so it is always `true`. Store the result of the predicate instead:

_Java-only: storing the result of a predicate_

```java
Predicate isWidget = header("type").isEqualTo("widget");

from("jms:queue:order")
    .process(exchange -> exchange.getMessage().setHeader("isWidget", isWidget.matches(exchange)))
    .to("direct:next");
```

For a flag that is known when the route is built, the Java DSL has `PredicateBuilder.constant(boolean)`, a predicate that is always `true` or always `false`:

```java
Predicate audit = PredicateBuilder.constant(Boolean.getBoolean("audit.enabled"));
```

Then use it in the route, such as `.filter(audit)`.

## Negating a Predicate

You can use the **not** method on the `PredicateBuilder` to negate a predicate.

First, we import the static method `not`, so it makes our route nice and easy to read:

```java
import static org.apache.camel.builder.PredicateBuilder.not;
```

And then we can use it to enclose an existing predicate and negate it as the example shows:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .choice()
        .when(not(header("username").regex("goofy|pluto"))).to("mock:people")
        .otherwise().to("mock:animals")
    .end();
```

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

## Compound Predicates

You can also create compound predicates using boolean operators such as `and, or, not` and many others.

The `PredicateBuilder` class below is only available in the Java DSL. In every DSL, you can combine conditions with the `&&` (and) and `||` (or) operators of the [Simple](../components/4.22.x/languages/simple-language.md) language. See [Combining multiple expressions](../components/4.22.x/languages/simple-operators.md#_combining_multiple_expression_using_and_or_operator) for details.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .filter(simple("${header.title} contains 'Camel' && ${header.type} == 'gold'"))
        .to("mock:gold");
```

```xml
<route>
    <from uri="direct:start"/>
    <filter>
        <simple>${header.title} contains 'Camel' &amp;&amp; ${header.type} == 'gold'</simple>
        <to uri="mock:gold"/>
    </filter>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.title} contains 'Camel' && ${header.type} == 'gold'"
            steps:
              - to:
                  uri: mock:gold
```

Using the [`PredicateBuilder`](https://www.javadoc.io/doc/org.apache.camel/camel-support/latest/org/apache/camel/support/builder/PredicateBuilder.html) class, you can combine predicates **from different Expression Languages** based on logical operators and comparison operators:

-   `not`, `and`, `or`
    
-   `isNull`, `isNotNull`
    
-   `isEqualTo`, `isGreaterThan`, `isLessThan`
    
-   `startsWith`, `endsWith`
    
-   `in` ("any of X predicates stands true")
    

Additionally, with `PredicateBuilder` you can create regular expressions and use them as predicates, applying them to the result of an expression, e.g.

```java
PredicateBuilder.regex(header("foo"), "\\d{4}");
```

applies the regular expression to the foo header.

Combining different Expression Languages is also possible, e.g.:

```java
PredicateBuilder.and(XPathBuilder.xpath("/bookings/flights"), simple("${exchangeProperty.country} == 'Spain'"))
```

The sample below demonstrates further use cases:

_Java-only: compound predicates with PredicateBuilder_

```java
// We define 3 predicates based on some user roles
// we have static imported and/or from org.apache.camel.builder.PredicateBuilder

// First we have a regular user that is just identified having a username header
Predicate user = header("username").isNotNull();

// The admin user must be a user AND have a admin header as true
Predicate admin = and(user, header("admin").isEqualTo("true"));

// And God must be an admin and (either have type god or a special message containing Camel Rider)
Predicate god = and(admin, or(body().contains("Camel Rider"), header("type").isEqualTo("god")));

// As you can see with the predicates above we can stack them to build compound predicates

// In our route below we can create a nice content based router based on the predicates we
// have defined. Then the route is easy to read and understand.
// We encourage you to define complex predicates outside the fluent router builder as
// it will just get a bit complex for humans to read
from("direct:start").choice()
    .when(god).to("mock:god")
    .when(admin).to("mock:admin")
    .when(user).to("mock:user")
    .otherwise().to("mock:guest")
.end();
```