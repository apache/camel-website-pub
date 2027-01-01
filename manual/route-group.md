# Route Groups

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

When several routes do one job, give them the same _group_. Then you can see them as one, and stop or start them together. Here, two routes handle orders:

**Java**

```java
from("jms:queue:orders").routeId("validate").group("order")
    .to("bean:orderService?method=validate")
    .to("direct:process");

from("direct:process").routeId("process").group("order")
    .to("bean:orderService?method=process")
    .to("jms:queue:invoices");
```

**XML**

```xml
<routes>
  <route id="validate" group="order">
      <from uri="jms:queue:orders"/>
      <to uri="bean:orderService?method=validate"/>
      <to uri="direct:process"/>
  </route>
  <route id="process" group="order">
      <from uri="direct:process"/>
      <to uri="bean:orderService?method=process"/>
      <to uri="jms:queue:invoices"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    id: validate
    group: order
    from:
      uri: jms:queue:orders
      steps:
        - to:
            uri: bean:orderService
            parameters:
              method: validate
        - to:
            uri: direct:process
- route:
    id: process
    group: order
    from:
      uri: direct:process
      steps:
        - to:
            uri: bean:orderService
            parameters:
              method: process
        - to:
            uri: jms:queue:invoices
```

A group is only a name. It does not change how the routes work.

## With the Camel CLI

`camel get group` shows the numbers of the groups, and `camel top group` which ones are busy:

```text
 NAME  GROUP  ROUTES  STATUS   AGE  COVER  TOTAL  FAIL  INFLIGHT  MEAN  MAX
 shop  order       2  Started   6s    2/2     12     0         0     0    6
```

To stop and start all routes of the group, and to list them:

```bash
camel cmd stop-group shop --id=order
camel cmd start-group shop --id=order
camel get route shop --group=order
```

**How messages are counted**: a message counts once when it comes into the group. Above, each order goes through both routes, and `TOTAL` is the number of orders and not twice of it. When a route outside of the group calls two of its routes, one after the other, these are two.

## Routes from a template

The routes of a [route template](route-template.md) can have a group too:

**Java**

```java
templatedRoute("greeting")
    .group("greetings")
    .parameter("name", "one")
    .parameter("text", "Hello");
```

**XML**

```xml
<templatedRoute routeTemplateRef="greeting" group="greetings">
    <parameter name="name" value="one"/>
    <parameter name="text" value="Hello"/>
</templatedRoute>
```

**YAML**

```yaml
- templatedRoute:
    routeTemplateRef: greeting
    group: greetings
    parameters:
      - name: name
        value: one
      - name: text
        value: Hello
```

## In Java

The [route controller](route-controller.md) starts and stops a group:

```java
context.getRouteController().stopRouteGroup("order");
context.getRouteController().startRouteGroup("order");
```

For anything else, get the routes of the group:

```java
for (Route route : context.getRoutesByGroup("order")) {
    context.getRouteController().suspendRoute(route.getId());
}
```

## Numbers in Java and JMX

With [JMX](jmx.md), each group has an MBean with the numbers, and with operations to start and stop it. In Java:

```java
ManagedCamelContext managed = context.getCamelContextExtension()
    .getContextPlugin(ManagedCamelContext.class);
ManagedRouteGroupMBean group = managed.getManagedRouteGroup("order");

LOG.info("{} of {} orders failed",
    group.getExchangesFailed(), group.getExchangesTotal());
```