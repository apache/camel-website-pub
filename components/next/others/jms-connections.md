# JMS - Connections

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to JMS Component](../jms-component.md)

TLS, passwords that change, several brokers, and application servers. For the first steps, see [Connecting to a broker](../jms-component.md#_connecting_to_a_broker).

## TLS

The component has no options for TLS, as the client library of the broker makes the connection. For Artemis, set it in the address:

```properties
camel.beans.artemisCF.brokerURL = tcp://broker:61617?sslEnabled=true&trustStorePath=trust.p12&trustStorePassword=secret
```

For IBM MQ, set `setSSLCipherSuite(...)` on the `MQConnectionFactory`, and for a trust store of your own also `setSSLSocketFactory(...)`.

## Several Brokers

Make a component for each broker, each with its own connection factory. Its name is the name that you use in your routes:

**Application properties**

```properties
camel.beans.shipping = #class:org.apache.camel.component.jms.JmsComponent
camel.beans.shipping.connectionFactory = #bean:shippingCF
```

**XML**

```xml
<bean name="shipping" type="org.apache.camel.component.jms.JmsComponent">
  <properties>
    <property key="connectionFactory" value="#bean:shippingCF"/>
  </properties>
</bean>
```

This route moves the messages from one broker to the other:

**Java**

```java
from("jms:queue:orders")
    .to("shipping:queue:orders");
```

**XML**

```xml
<route>
  <from uri="jms:queue:orders"/>
  <to uri="shipping:queue:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:orders
      steps:
        - to:
            uri: shipping:queue:orders
```

Two brokers have no common transaction. So after a crash, a message can be in both.

## A Password That Changes

Camel can reload your routes when a secret in a [vault](../../../manual/vaults.md) changes. For this, set the user and the password on the component, and not on the connection factory:

```properties
camel.component.jms.username = orders
camel.component.jms.password = {{aws:jms/password}}
```

 
| The password is set on | After it has changed |
| --- | --- |
| The component, or the endpoint | New connections use the new password |
| The connection factory | It keeps the old one, until your application is started again |

-   **The pool** of the example page works with this. A Spring `CachingConnectionFactory` or `SingleConnectionFactory` does not: with a `username` on the component, Camel cannot create the endpoint.
    
-   **In an endpoint**, write `password=RAW({{aws:jms/password}})`. Without `RAW`, a plus sign or `&` in the password breaks it.
    

## A Connection Factory From JNDI

In an application server, such as WildFly or WebLogic, the connection factory is in its directory:

_Java-only: a connection factory from JNDI_

```java
ConnectionFactory cf = InitialContext.doLookup("jms/connectionFactory");

JmsComponent jms = context.getComponent("jms", JmsComponent.class);
jms.setConnectionFactory(cf);
```