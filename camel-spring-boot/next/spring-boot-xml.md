# Spring Boot XML

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 3.9**

Support for using Spring XML files containing Camel XML routes.

However this is not a recommended practice as Camel XML is creating and managing a `SpringCamelContext` created by standard Spring framework that predates Spring Boot.

For routes in XML files without a `<camelContext>`, use the `camel-xml-io-dsl-starter` instead, as described in [Adding XML routes](spring-boot.md#_adding_xml_routes).

## Using a Spring XML file

Add the starter:

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-spring-boot-xml-starter</artifactId>
</dependency>
```

Spring Boot does not load Spring XML files by itself. It also does not load the `META-INF/spring/*.xml` files that the Spring `Main` of Camel loads. Import the file with `@ImportResource` on the application class:

```java
@SpringBootApplication
@ImportResource("classpath:camel-context.xml")
public class MyApplication {

    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

The file `src/main/resources/camel-context.xml` declares the routes in a `<camelContext>`:

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
       http://camel.apache.org/schema/spring http://camel.apache.org/schema/spring/camel-spring.xsd">

    <camelContext xmlns="http://camel.apache.org/schema/spring">
        <route id="xml">
            <from uri="timer:foo?period=1000"/>
            <setBody>
                <simple>Hello World from camel-context.xml</simple>
            </setBody>
            <log message="${body}"/>
        </route>
    </camelContext>
</beans>
```

This `<camelContext>` is the `CamelContext` of the application: Spring Boot does not create a second one. The starter configures it with the `camel.*` properties of Spring Boot, such as `camel.main.name`. The `RouteBuilder` beans of the application are added to it too, so Java and XML routes run in the same `CamelContext`.

The timer does not keep the JVM running. In an application without a web server, also set `camel.main.run-controller=true`, or the application exits before the timer fires. See [Keeping the application alive](spring-boot.md#_keeping_the_application_alive).