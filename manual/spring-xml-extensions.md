# Spring XML

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

In a Spring XML file, a `<camelContext>` element with your routes is next to your Spring beans. Many older applications work like this, and it is still supported.

> **Tip**
> For a new application, use the [XML DSL, YAML DSL or Java DSL](dsl.md). They need no Spring, and they work with Camel CLI. See [Move to the XML DSL](#_move_to_the_xml_dsl).

## Example

This route asks a Spring bean for the price of an order:

camel-context.xml

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
         http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
         http://camel.apache.org/schema/spring http://camel.apache.org/schema/spring/camel-spring.xsd">

  <bean id="prices" class="com.acme.PriceService"/>

  <camelContext id="shop" xmlns="http://camel.apache.org/schema/spring">
    <route id="orders">
      <from uri="direct:orders"/>
      <bean ref="prices" method="priceOf"/>
      <log message="The price is ${body}"/>
    </route>
  </camelContext>

</beans>
```

You need this dependency:

**Spring**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-spring-xml</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-spring-boot-xml-starter</artifactId>
</dependency>
```

Camel starts and stops together with the Spring application context. To start it from a `main` method, use [Spring Main](../components/4.22.x/others/spring-main.md). On Spring Boot, load the file with `@ImportResource("classpath:camel-context.xml")`.

## Move to the XML DSL

The routes are almost the same in the XML DSL. This is the example from above:

shop.camel.xml

```xml
<camel>

  <bean name="prices" type="com.acme.PriceService"/>

  <route id="orders">
    <from uri="direct:orders"/>
    <bean ref="prices" method="priceOf"/>
    <log message="The price is ${body}"/>
  </route>

</camel>
```

 
| Spring XML | XML DSL |
| --- | --- |
| `<beans>` with `<camelContext>` | `<camel>`, without namespaces |
| `<bean id="..." class="...">` | `<bean name="..." type="...">` |
| `<property name="..." value="..."/>` in a bean | `<property key="..." value="..."/>`, inside `<properties>` |
| Settings on `<camelContext>`, such as `streamCache` | [Properties](../components/4.22.x/others/main.md) in `application.properties`, such as `camel.main.streamCachingEnabled` |
| `<onException>` and `<errorHandler>` in `<camelContext>` | [`<routeConfiguration>`](route-configuration.md) |
| `${key}` of Spring | `{{key}}`, see [Property Placeholders](using-propertyplaceholder.md) |

Camel CLI and the XML DSL do not load a file that starts with `<beans>`.

## Configuring Components and Endpoints

A Spring bean with the name of a component replaces this component. Here, all `activemq:` endpoints use the connection factory of the bean:

```xml
<bean id="activemq" class="org.apache.camel.component.activemq.ActiveMQComponent">
  <property name="connectionFactory">
    <bean class="org.apache.activemq.ActiveMQConnectionFactory">
      <property name="brokerURL" value="tcp://someserver:61616"/>
    </bean>
  </property>
</bean>
```

## Routes in Java

A `<camelContext>` can use your [`RouteBuilder`](java-dsl.md) classes. There are three ways to say which ones:

 
| Element | Which routes |
| --- | --- |
| `<routeBuilder ref="myRoutes"/>` | The bean with this id |
| `<packageScan>` | All `RouteBuilder` classes of a package, and of the packages below it. Camel makes the objects. |
| `<contextScan/>` | All `RouteBuilder` beans of Spring, such as classes with `@Component` |

```xml
<camelContext xmlns="http://camel.apache.org/schema/spring">
  <packageScan>
    <package>com.acme.routes</package>
    <excludes>**.*Special*</excludes>
  </packageScan>
</camelContext>
```

`<packageScan>` and `<contextScan>` can have `<includes>` and `<excludes>`, and the excludes win. In a pattern, `?` is one character, `*` is any number of characters, and `**` is any number of packages.

For `<contextScan>`, Spring must find the classes first:

```xml
<context:component-scan base-package="com.acme.routes"/>

<camelContext xmlns="http://camel.apache.org/schema/spring">
  <contextScan/>
</camelContext>
```

## Configuring Camel in Spring XML

The other pages of this manual configure Camel with Java, the `camel.main.*` options in `application.properties`, and the XML and YAML DSL. In a Spring XML file, the `<camelContext>` element has its own attributes and child elements for the same configuration. This section shows them.

### CamelContext attributes

```xml
<camelContext id="myCamel" trace="true" streamCache="true" xmlns="http://camel.apache.org/schema/spring">
  ...
</camelContext>
```

 
| Attribute | Description |
| --- | --- |
| `id` | The name of the CamelContext. It is also used in the [JMX](jmx.md) names. |
| `autoStartup` | Set to `false` to not start the routes when Camel starts. See [Route Startup Ordering and Autostartup](configuring-route-startup-ordering-and-autostartup.md). |
| `trace` | Set to `true` to enable the [Tracer](tracer.md), or `standby` to make it available to turn on later. |
| `traceLoggingFormat` | The format of the lines that the [Tracer](tracer.md) logs. |
| `backlogTrace` | Set to `true` to enable the [Backlog Tracer](tracer.md). |
| `streamCache` | Set to `false` to turn off [Stream Caching](stream-caching.md). |
| `delayer` | The delay in milliseconds of the [delayer](tracer.md#_using_delayer). |
| `typeConverterStatisticsEnabled` | Set to `true` to collect the statistics of the [Type Converter](type-converter.md). |
| `useMDCLogging` | Set to `true` to use the [MDC](mdc.md) logging. |
| `loadHealthChecks` | Set to `true` to load the custom [Health Checks](health-check.md) from the classpath. |
| `threadNamePattern` | The pattern of the thread names. See [Threading Model](threading-model.md). |
| `managementNamePattern` | The pattern of the name in the [JMX](jmx.md) names, for example `#name#`. |
| `errorHandlerRef` | The error handler that all routes use. See [Error handler](#_error_handler). |

### JMX

The `<jmxAgent>` element configures [JMX](jmx.md). For example, to turn off JMX:

```xml
<camelContext id="camel" xmlns="http://camel.apache.org/schema/spring">
  <jmxAgent id="agent" disabled="true"/>
  ...
</camelContext>
```

Or to only collect the statistics of the routes:

```xml
<camelContext id="camel" xmlns="http://camel.apache.org/schema/spring">
  <jmxAgent id="agent" statisticsLevel="RoutesOnly"/>
  ...
</camelContext>
```

### Stream caching

The `<streamCaching>` element configures [Stream Caching](stream-caching.md). It has the same options as the `camel.main.streamCaching*` options:

```xml
<camelContext streamCache="true" xmlns="http://camel.apache.org/schema/spring">

  <streamCaching id="myCacheConfig" bufferSize="16384" spoolEnabled="true" spoolDirectory="/tmp/cachedir"
                 spoolThreshold="65536" spoolUsedHeapMemoryThreshold="70" anySpoolRules="true"/>

  <route>
    <from uri="direct:c"/>
    <to uri="mock:c"/>
  </route>

</camelContext>
```

A custom `SpoolRule` is a `<bean>`, which `spoolRules` refers to. Separate more rules with commas:

```xml
<bean id="mySpoolRule" class="com.foo.MySpoolRule"/>

<camelContext xmlns="http://camel.apache.org/schema/spring">
  <streamCaching id="myCacheConfig" spoolEnabled="true" spoolDirectory="/tmp/cachedir" spoolRules="mySpoolRule"/>
  ...
</camelContext>
```

### Thread pools

The `<threadPoolProfile>` element defines a thread pool profile, and `<threadPool>` a thread pool, as described in [Threading Model](threading-model.md). An EIP refers to them with `executorService`:

```xml
<camelContext xmlns="http://camel.apache.org/schema/spring">

    <!-- change the default profile -->
    <threadPoolProfile id="defaultThreadPoolProfile" defaultProfile="true" poolSize="5" maxPoolSize="10"/>

    <!-- a profile that EIPs can use -->
    <threadPoolProfile id="fooProfile" poolSize="20" maxPoolSize="50" maxQueueSize="-1"/>

    <!-- a thread pool that EIPs can share -->
    <threadPool id="myPool" threadName="myPool" poolSize="20" maxPoolSize="50"/>

    <route>
       <from uri="direct:start"/>
       <multicast aggregationStrategy="myStrategy" executorService="fooProfile">
          ...
       </multicast>
    </route>
</camelContext>
```

### Route controller

The `<routeController>` element configures the [Route Controller](route-controller.md), such as the supervising route controller:

```xml
<camelContext xmlns="http://camel.apache.org/schema/spring">
    <routeController id="myController"
                     supervising="true" initialDelay="1000" threadPoolSize="2"
                     backOffDelay="5000" backOffMaxAttempts="3"/>
    <route>
      <from uri="file:foo/cake"/>
      <to uri="log:cake"/>
    </route>
</camelContext>
```

### Error handler

The `<errorHandler>` element of a route or a route configuration, as shown in [Error Handler](error-handler.md), works in Spring XML too.

Spring XML can also define an error handler outside the routes with the `<errorHandler>` element of the `[http://camel.apache.org/schema/spring](http://camel.apache.org/schema/spring)` namespace. Its `type` is `DefaultErrorHandler`, `DeadLetterChannel`, `NoErrorHandler` or `TransactionErrorHandler`. The `errorHandlerRef` attribute refers to it by its id, and sets the error handler:

-   for all routes, on the `<camelContext>` tag
    
-   for one route, on the `<route>` tag
    
-   for a part of a route, on the `<policy>` or `<transacted>` tag
    

```xml
<camel:errorHandler id="deadLetterErrorHandler" type="DeadLetterChannel" deadLetterUri="mock:dead">
  <camel:redeliveryPolicy maximumRedeliveries="3" redeliveryDelay="250"/>
</camel:errorHandler>

<camel:camelContext errorHandlerRef="deadLetterErrorHandler">
  <camel:route>
    <camel:from uri="direct:in"/>
    <camel:to uri="mock:result"/>
  </camel:route>
</camel:camelContext>
```

The error handler can also be a `<bean>` of an error handler builder, such as `org.apache.camel.builder.DeadLetterChannelBuilder`:

```xml
<bean id="myDeadLetterErrorHandler" class="org.apache.camel.builder.DeadLetterChannelBuilder">
    <property name="deadLetterUri" value="mock:dead"/>
</bean>

<camelContext xmlns="http://camel.apache.org/schema/spring">
    <route errorHandlerRef="myDeadLetterErrorHandler">
        <from uri="direct:in"/>
        <to uri="mock:result"/>
    </route>
</camelContext>
```

### Route configurations

[Route configurations](route-configuration.md) can be in `<routeConfigurationContext>` snippets in separate XML files:

```xml
<routeConfigurationContext id="myConf" xmlns="http://camel.apache.org/schema/spring">
    <routeConfiguration id="xmlError">
        <onException>
            <exception>java.lang.Exception</exception>
            <handled><constant>true</constant></handled>
            <log message="XML WARN: ${exception.message}"/>
        </onException>
    </routeConfiguration>
</routeConfigurationContext>
```

The `<camelContext>` refers to these snippets by their ids, and a route assigns which configuration to use:

```xml
<camelContext id="myCamel" xmlns="http://camel.apache.org/schema/spring">

    <!-- refer to the ID on the context that has the route configurations (see above) -->
    <routeConfigurationContextRef ref="myConf"/>

    <!-- routes can then assign which configuration to use -->
    <route routeConfigurationId="xmlError">
        <from uri="timer:xml?period=5s"/>
        <log message="I am XML"/>
        <throwException exceptionType="java.lang.Exception" message="Some kind of XML error"/>
    </route>
</camelContext>
```

### Services as beans

Camel uses a `<bean>` of a Camel service type, such as a `ShutdownStrategy`, `UuidGenerator` or `CamelClusterService`, instead of its own. The list of these types is in [Additional configuration of Spring XML](#_additional_configuration_of_spring_xml).

For example, to set the timeout of the [graceful shutdown](graceful-shutdown.md) to 30 seconds, and to use the `SimpleUuidGenerator` as [UuidGenerator](extending-camel.md#_uuid_generator):

```xml
<bean id="shutdownStrategy" class="org.apache.camel.impl.engine.DefaultShutdownStrategy">
  <property name="timeout" value="30"/>
</bean>

<bean id="simpleUuid" class="org.apache.camel.support.SimpleUuidGenerator"/>

<camelContext id="camel" xmlns="http://camel.apache.org/schema/spring">
  ...
</camelContext>
```

The same goes for a [cluster service](clustering.md):

```xml
<bean id="zx" class="org.apache.camel.component.zookeeper.cluster.ZooKeeperClusterService">
  <property name="id" value="node-1"/>
  <property name="basePath" value="/camel/cluster"/>
  <property name="nodes" value="localhost:2181"/>
</bean>
```

### Bridging Spring and Camel property placeholders

> **Note**
> If you are using Spring Boot then this does not apply.

The Spring Framework does not allow third-party frameworks such as Apache Camel to hook into the Spring property placeholder mechanism. However, you can bridge Spring and Camel by declaring a Spring bean with the type `org.apache.camel.spring.spi.BridgePropertyPlaceholderConfigurer`, which is a Spring `org.springframework.beans.factory.config.PropertyPlaceholderConfigurer` type.

To bridge Spring and Camel you must define a single bean as shown below:

```xml
<!-- bridge spring property placeholder with Camel -->
<!-- you must NOT use the <context:property-placeholder at the same time, only this bridge bean -->
<bean id="bridgePropertyPlaceholder" class="org.apache.camel.spring.spi.BridgePropertyPlaceholderConfigurer">
  <property name="location" value="classpath:org/apache/camel/component/properties/cheese.properties"/>
</bean>
```

You **must not** use the spring `<context:property-placeholder>` namespace at the same time; this is not possible.

After declaring this bean, you can define property placeholders using both the Spring style, and the Camel style within the `<camelContext>` tag as shown below:

```xml
<!-- a bean that uses Spring property placeholder -->
<!-- the ${hi} is a spring property placeholder -->
<bean id="hello" class="org.apache.camel.component.properties.HelloBean">
  <property name="greeting" value="${hi}"/>
</bean>

<camelContext xmlns="http://camel.apache.org/schema/spring">
  <!-- in this route we use Camels property placeholder {{ }} style -->
  <route>
    <from uri="direct:{{cool.bar}}"/>
    <bean ref="hello"/>
    <to uri="{{cool.end}}"/>
  </route>
</camelContext>
```

The hello bean uses Spring property placeholders with the `${}` notation, and the Camel routes use the Camel placeholder notation with `{{key}}`.

Spring resolves `${key}` placeholders only in the Spring beans. Camel reads the routes of `<camelContext>`, so a `${key}` in a route, such as in the `uri` of `<from>`, is not resolved: it stays as it is, and the endpoint gets the text `${key}`. Use `{{key}}` in the routes. With the bridge bean, Camel resolves it from the Spring properties.

## Additional configuration of Spring XML

Camel looks for beans of these types in the Spring application context, and uses them instead of its own services.

Define one bean at most of these types. When there are more, Camel uses none of them.

 
| Type | Description |
| --- | --- |
| `AsyncProcessorAwaitManager` | A custom async process await manager. |
| `BacklogTracer` | A custom [BacklogTracer](tracer.md). |
| `ClassResolver` | A custom class resolver. More details at [Class and resource resolvers](extending-camel.md#_class_and_resource_resolvers). |
| `Debugger` | To use a [Debugger](debugger.md) usually for tooling. |
| `DevConsoleRegistry` | A custom [Developer Console](camel-console.md) registry. |
| `EndpointServiceRegistry` | A custom endpoint service registry. |
| `EventFactory` | A custom event factory. |
| `ExecutorServiceManager` | A custom executor service manager. More details at [Threading Model](threading-model.md). |
| `FactoryFinderResolver` | A custom factory finder. |
| `HeadersMapFactory` | A custom HeadersMapFactory implementation. |
| `HealthCheckRegistry` | A custom [HealthCheckRegistry](health-check.md) implementation. |
| `InflightRepository` | A custom in flight repository. |
| `Logger` | To use provided org.slf4j.Logger for [Log](../components/4.22.x/log-component.md) component and [log() EIP](../components/4.22.x/eips/log-eip.md). |
| `ManagementObjectNameStrategy` | A custom strategy for naming `MBeans` for [management](jmx.md). |
| `ManagementStrategy` | A custom strategy for [management](jmx.md), for example, JMX management. |
| `MessageHistoryFactory` | A custom MessageHistoryFactory implementation. |
| `ModelJAXBContextFactory` | A custom model JAXB ContextFactory |
| `NodeIdFactory` | A custom node id factory. |
| `PackageScanClassResolver` | A custom package scan resolver. More details at [Class and resource resolvers](extending-camel.md#_class_and_resource_resolvers). |
| `ProcessorFactory` | A custom processor factory. |
| `PropertiesComponent` | A custom [properties component](using-propertyplaceholder.md). |
| `ReactiveExecutor` | A custom reactive executor. |
| `Registry` | A custom bean registry. By default, Camel will use Spring ApplicationContext (when using Spring) as registry. |
| `RouteController` | A custom [Route Controller](route-controller.md). |
| `RuntimeEndpointRegistry` | A custom `RuntimeEndpointRegistry` implementation. |
| `ShutdownStrategy` | A custom shutdown strategy. |
| `StreamCachingStrategy` | A custom [Stream caching](stream-caching.md) strategy. |
| `ThreadPoolFactory` | A custom thread pool factory. More details at [Threading Model](threading-model.md). |
| `Tracer` | A custom [Tracer](tracer.md). |
| `TypeConverterRegistry` | A custom [type converter](type-converter.md) registry. |
| `UnitOfWorkFactory` | Custom `UnitOfWork` implementations created by the factory. |
| `UuidGenerator` | A custom [UuidGenerator](extending-camel.md#_uuid_generator). |

You can define any number of beans of these types:

 
| Type | Description |
| --- | --- |
| `CamelClusterService` | To detect [Clustering](clustering.md) services. |
| `DevConsole` | To add custom [Developer Consoles](camel-console.md). |
| `EndpointStrategy` | Custom endpoint strategies. |
| `EventNotifier` | Custom event notifiers. |
| `HealthCheckRepository` | To use Camel [Health Check](health-check.md) repositories. |
| `InterceptStrategy` | To use your own [Intercept](../components/4.22.x/eips/intercept.md) that intercepts every processing step in all routes in the [CamelContext](camelcontext.md). For instance, you can use this to do an AOP like performance timer interceptor. |
| `LifecycleStrategy` | Custom lifecycle strategies. |
| `LogListener` | Custom `LogListener` implementations. |
| `ModelLifecycleStrategy` | Custom model lifecycle strategies. |
| `RoutePolicyFactory` | A custom route policy factory to create a route policy for every route. |
| `ThreadPoolProfile` | To add [thread pool profiles](threading-model.md). |
| `TypeConverters` | To add [type converters](type-converter.md). |

For Camel on Spring Boot, see [CamelContext Auto Configuration](camelcontext-autoconfigure.md). The [Spring Boot classic XML](https://github.com/apache/camel-spring-boot-examples/tree/main/xml-import) example loads a Spring XML file in Spring Boot.

## Troubleshooting

### Unable to locate Spring NamespaceHandler

Spring finds the Camel XML namespace through the `META-INF/spring.handlers` and `META-INF/spring.schemas` files in the `camel-spring-xml` JAR.

The error `Unable to locate Spring NamespaceHandler for XML schema namespace [[http://camel.apache.org/schema/spring](http://camel.apache.org/schema/spring)]`, or an error that Spring cannot find the Camel XSD, such as `SAXParseException: cvc-complex-type.2.4.c: The matching wildcard is strict, but no declaration can be found for element 'camelContext'`, means that this JAR is not on the classpath. Add the `camel-spring-xml` dependency, or `camel-spring-boot-xml-starter` on Spring Boot, as shown in [the example](#_example).

### Uber JAR

An uber JAR (fat JAR) puts the content of many JARs into one JAR. Several Spring and Camel JARs have their own `META-INF/spring.handlers` and `META-INF/spring.schemas` files. The uber JAR must have all their lines, not only the file of one JAR.

With the `maven-shade-plugin`, append these files with the `AppendingTransformer`:

```xml
<transformers>
  <transformer implementation="org.apache.maven.plugins.shade.resource.AppendingTransformer">
    <resource>META-INF/spring.handlers</resource>
  </transformer>
  <transformer implementation="org.apache.maven.plugins.shade.resource.AppendingTransformer">
    <resource>META-INF/spring.schemas</resource>
  </transformer>
</transformers>
```

### The IDE and the XSD

At runtime, Spring reads the Camel XSD from the `camel-spring-xml` JAR. The `META-INF/spring.schemas` file maps `[http://camel.apache.org/schema/spring/camel-spring.xsd](http://camel.apache.org/schema/spring/camel-spring.xsd)` to the copy in the JAR.

An IDE can download the XSD from the website instead, which can be from another Camel version than yours. The IDE can then accept an option that fails at startup, or flag an option that works. Check the `camel-spring.xsd` in the `camel-spring-xml` JAR of your Camel version.

### Mixed Camel versions

A `NoSuchMethodError`, `NoClassDefFoundError` or `ClassNotFoundException` at startup often means that the classpath has Camel JARs of different versions. All Camel JARs must have the same version.

Import the `camel-bom` and leave out the versions of the Camel dependencies:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.apache.camel</groupId>
      <artifactId>camel-bom</artifactId>
      <version>${camel.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

On Spring Boot, import `org.apache.camel.springboot:camel-spring-boot-bom` instead. Run `mvn dependency:tree` to see which versions end up on the classpath.