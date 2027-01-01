# Variables

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A variable keeps a value under a name, beside the message. Use it for what the route needs later, but the next system must not get: unlike headers, Camel does not send variables to other systems. Which one to use is in [Headers, exchange properties or variables](exchange.md#_headers_exchange_properties_or_variables).

## Example

This route keeps two values of an order, and writes a text with them:

**Java**

```java
from("kafka:order.in")
  .setVariable("customerId", jq(".customer.custId"))
  .setVariable("country", jq(".customer.address.co"))
  .transform().simple("Order received from customer ${variable.customerId} in ${variable.country}")
  .to("kafka:order.event");
```

**XML**

```xml
<route>
    <from uri="kafka:order.in"/>
    <setVariable name="customerId">
        <jq>.customer.custId</jq>
    </setVariable>
    <setVariable name="country">
        <jq>.customer.address.co</jq>
    </setVariable>
    <transform>
        <simple>Order received from customer ${variable.customerId} in ${variable.country}</simple>
    </transform>
    <to uri="kafka:order.event"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:order.in
      steps:
        - setVariable:
            name: customerId
            expression:
              jq:
                expression: .customer.custId
        - setVariable:
            name: country
            expression:
              jq:
                expression: .customer.address.co
        - transform:
            expression:
              simple:
                expression: "Order received from customer ${variable.customerId} in ${variable.country}"
        - to:
            uri: kafka:order.event
```

The EIPs for variables are [Set Variable](../components/4.22.x/eips/setVariable-eip.md), [Set Variables](../components/4.22.x/eips/setVariables-eip.md), [Remove Variable](../components/4.22.x/eips/removeVariable-eip.md) and [Convert Variable To](../components/4.22.x/eips/convertVariableTo-eip.md). In [Simple](../components/4.22.x/languages/simple-language.md), read a variable with `${variable.name}`.

## Scopes

By default, a variable belongs to one message. With a prefix, messages share it:

  
| Scope | Name | Kept |
| --- | --- | --- |
| Message | `name` | Until the exchange is done |
| Route | `route:name` for the current route, or `route:routeId:name` | Until the route is removed |
| Group | `group:groupName:name` | Until Camel stops |
| Application | `global:name` | Until Camel stops |

The group is only a name that you choose, for the routes that share something.

> **Important**
> The variables of a route, a group and the application are in memory. They are gone after a restart, and each instance of the application has its own. Camel can work on several messages at the same time, so the steps "read, change, write" of two messages can mix, and one change is lost.

### Where the Variables of a Message Go

 
| The message goes | Its variables |
| --- | --- |
| To another route with `direct:` | Are there, and what the other route sets is there afterwards |
| To another route with `seda:`, or to a Wire Tap | Are there as a copy |
| Into the parts of a [Split](../components/4.22.x/eips/split-eip.md) | Are in each part as a copy. What a part sets is lost, unless the aggregation strategy returns the exchange of that part. |
| To the dead letter channel, or to `onException` | Are there |
| To another system: Kafka, JMS, HTTP and so on | Are **not** sent. Set a header for what the other side needs. |

## Remember Something for the Next Message

A route variable is still there when the next message comes. This route asks only for the items that are new since the last time (the variable is empty at first):

**Java**

```java
from("timer:poll?period=60000").routeId("poll")
    .toD("https://example.com/items?since=${variable.route:lastId}")
    .setVariable("route:lastId").jsonpath("$.lastId");
```

**XML**

```xml
<route id="poll">
    <from uri="timer:poll?period=60000"/>
    <toD uri="https://example.com/items?since=${variable.route:lastId}"/>
    <setVariable name="route:lastId">
        <jsonpath>$.lastId</jsonpath>
    </setVariable>
</route>
```

**YAML**

```yaml
- route:
    id: poll
    from:
      uri: timer:poll
      parameters:
        period: 60000
      steps:
        - toD:
            uri: https://example.com/items
            parameters:
              since: "${variable.route:lastId}"
        - setVariable:
            name: route:lastId
            expression:
              jsonpath:
                expression: $.lastId
```

One route can also set a variable of another one, with the id of that route. The second route reads it without its own id:

**Java**

```java
from("direct:start").routeId("first")
    // sets variable in another route
    .setVariable("route:second:foo").constant("Hello World")
    .to("mock:end");

from("direct:second").routeId("second")
    // use variable from this route
    .setBody().variable("route:foo");
```

**XML**

```xml
<routes>
  <route id="first">
      <from uri="direct:start"/>
      <setVariable name="route:second:foo">
          <constant>Hello World</constant>
      </setVariable>
      <to uri="mock:end"/>
  </route>
  <route id="second">
      <from uri="direct:second"/>
      <setBody>
          <variable>route:foo</variable>
      </setBody>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    id: first
    from:
      uri: direct:start
      steps:
        - setVariable:
            name: route:second:foo
            expression:
              constant:
                expression: Hello World
        - to:
            uri: mock:end
- route:
    id: second
    from:
      uri: direct:second
      steps:
        - setBody:
            expression:
              variable:
                expression: route:foo
```

## Initial Values

The variables of the application, of routes and of groups can have a value from the start, in `application.properties`. After the prefix `camel.variable.`, there are dots instead of colons:

```properties
# for the application
camel.variable.greeting = Random number
camel.variable.random = 999

# for the route with the id myRoute
camel.variable.route.myRoute.gold = true

# for the group teamA
camel.variable.group.teamA.threshold = 100
```

A value of only digits becomes an `int` or a `long`, `true` and `false` become a `boolean`, and all others are a `String`. These are possible, too:

 
| Value | The variable is |
| --- | --- |
| `resource:file:/etc/user.json`, or `resource:classpath:user.json` | The content of the file |
| `#bean:myCheese` | The bean with this name. It must be there when Camel starts, such as a bean of Spring, or in `beans` of a YAML or XML file. A bean from `camel.beans.` does not work here. |
| `#class:com.foo.MyClassName` | A new object of this class |
| `#valueAs(float):1.23` | The value converted to this type |

## Keep the Message When You Call Something

When a route calls something, the reply normally replaces the body. With `variableReceive`, the reply goes to a variable, and the message stays as it is. In Java, use `toV`:

**Java**

```java
from("kafka:orders")
    // sends the order, and keeps the reply in the variable customer
    .toV("bean:customers?method=findForOrder", null, "customer")
    // the body is still the order
    .setHeader("vip", simple("${variable.customer.vip}"))
    .to("kafka:checked-orders");
```

**XML**

```xml
<route>
    <from uri="kafka:orders"/>
    <!-- sends the order, and keeps the reply in the variable customer -->
    <to uri="bean:customers?method=findForOrder" variableReceive="customer"/>
    <!-- the body is still the order -->
    <setHeader name="vip">
        <simple>${variable.customer.vip}</simple>
    </setHeader>
    <to uri="kafka:checked-orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:orders
      steps:
        # sends the order, and keeps the reply in the variable customer
        - to:
            uri: bean:customers
            parameters:
              method: findForOrder
            variableReceive: customer
        # the body is still the order
        - setHeader:
            name: vip
            expression:
              simple:
                expression: "${variable.customer.vip}"
        - to:
            uri: kafka:checked-orders
```

There are two options:

  
|  | `variableSend` | `variableReceive` |
| --- | --- | --- |
| Body | The variable is sent, instead of the body of the message | The reply goes to the variable. The body of the message does not change. |
| Headers | The headers of the message are sent | The headers of the reply go to variables, too, see below. The headers of the message do not change. |

They are available in these EIPs:

  
| EIP | `variableSend` | `variableReceive` |
| --- | --- | --- |
| To, To D, Enrich, Marshal, Unmarshal | yes | yes |
| Poll, Poll Enrich, From |  | yes |
| Wire Tap | yes |  |

### The Headers of the Reply

With `variableReceive` set to `customer`, the header `Content-Type` of the reply is in the variable `header:customer.Content-Type`. In Simple, read it with `${variable.header:customer.Content-Type}`. For the other scopes, the `header:` is after the scope:

 
| Variable | Variable with the header |
| --- | --- |
| `customer` | `header:customer.Content-Type` |
| `global:customer` | `global:header:customer.Content-Type` |
| `route:customer` | `route:header:customer.Content-Type` |
| `route:myRoute:customer` | `route:myRoute:header:customer.Content-Type` |
| `group:myGroup:customer` | `group:myGroup:header:customer.Content-Type` |

When the variable gets another reply, the headers of the previous one are removed first. They are found by the start of their name, so do not use a variable `a` together with one named `a.b`: a new reply in `a` also removes the headers of `a.b`.

### The Incoming Message in a Variable

With `variableReceive` on the `from`, or `fromV` in Java, the incoming body goes to a variable, and the body of the message is empty:

**Java**

```java
fromV("direct:start", "myKey")
    .transform().simple("Bye ${body}")
    .to("mock:foo")
    .setBody(variable("myKey"))
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start" variableReceive="myKey"/>
  <transform>
    <simple>Bye ${body}</simple>
  </transform>
  <to uri="mock:foo"/>
  <setBody>
    <variable>myKey</variable>
  </setBody>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      variableReceive: myKey
      steps:
        - transform:
            expression:
              simple:
                expression: "Bye ${body}"
        - to:
            uri: mock:foo
        - setBody:
            expression:
              variable:
                expression: myKey
        - to:
            uri: mock:result
```

Here, `mock:foo` gets only `Bye`, as the body is empty, and `mock:result` gets the incoming body.

## In Java Code

```java
// a variable of the message
exchange.setVariable("myKey", "some value");
String value = exchange.getVariable("myKey", String.class);

// the other scopes, with their prefix
exchange.setVariable("global:myKey", 123);
exchange.setVariable("route:myRouteId:myKey", 123);
Integer number = exchange.getVariable("group:teamA:myKey", Integer.class);

// without an exchange: the variables of the application, or of a route or a group with their prefix
Integer total = camelContext.getVariable("myKey", Integer.class);
Integer last = camelContext.getVariable("route:myRouteId:myKey", Integer.class);
```

## See the Values

`camel get variable` lists the variables of the application, the routes and the groups. They are also in the Camel TUI, in the [developer console](camel-console.md) and in JMX.

## Your Own Repository

Each scope is a `org.apache.camel.spi.VariableRepository`. To keep variables in a database, for example, implement one with an id of its own, and add it to the registry with the id as the name of the bean. The id is then the prefix: with the id `mydb`, use `mydb:name`. Implement `BrowsableVariableRepository` to see the variables in the tools as well.

The ids `exchange`, `header`, `global`, `route` and `group` belong to Camel. You can replace the repositories `global`, `route` and `group` with your own.