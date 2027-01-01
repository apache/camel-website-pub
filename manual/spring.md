# Spring

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

For a new application, use Camel on Spring Boot. Camel also runs in a Spring application without Spring Boot, and with classic Spring XML files.

## Spring Boot

Write a route in a class with `@Component`. Spring Boot finds it, and starts Camel. You can inject your own beans, and those of Camel, such as the `CamelContext` or a [`ProducerTemplate`](producertemplate.md):

_Java-only: a route as a Spring bean_

```java
import org.apache.camel.builder.RouteBuilder;
import org.springframework.stereotype.Component;

@Component
public class OrderRoute extends RouteBuilder {

    private final OrderService orderService;

    public OrderRoute(OrderService orderService) {
        this.orderService = orderService;
    }

    @Override
    public void configure() {
        from("file:orders")
            .bean(orderService, "process");
    }
}
```

Add `camel-spring-boot-starter`, and the starter of each component that you use, here `camel-file-starter` and `camel-bean-starter`. Routes in XML and YAML files work too. See [Camel Spring Boot](/camel-spring-boot/latest/) for the versions, the starters and the options.

## What Do You Want to Do?

 
| You want to | See |
| --- | --- |
| Use values of `application.properties` in a route | [Property Placeholders](using-propertyplaceholder.md) |
| Roll back a message and the database together | [Transactional Client](../components/4.22.x/eips/transactional-client.md), which uses the transaction manager of Spring |
| Test a route | [camel-test-spring-junit6](../components/4.22.x/others/test-spring-junit6.md), or [camel-test-spring-junit5](../components/4.22.x/others/test-spring-junit5.md) for JUnit 5 |
| Plug in a service, such as your own `UuidGenerator`, as a `@Bean` | [CamelContext Auto Configuration](camelcontext-autoconfigure.md) |
| Skip messages that were received before, with a Spring cache as the store | The [Idempotent Consumer](../components/4.22.x/eips/idempotentConsumer-eip.md), with a `SpringCacheIdempotentRepository` of `camel-spring` |
| Write routes in XML | The [XML DSL](../components/4.22.x/others/java-xml-io-dsl.md), which needs no Spring. An application with routes in a classic Spring XML file uses [Spring XML](spring-xml-extensions.md). |
| Run Spring XML files from a main class | [Spring Main](../components/4.22.x/others/spring-main.md) |

## Spring without Spring Boot

Add the `camel-spring` dependency, and define a `SpringCamelContext` as a `@Bean`. It starts when Spring has created all the beans. It does not look for `RouteBuilder` beans, so add the routes yourself:

_Java-only: a CamelContext in a Spring configuration class_

```java
@Configuration
public class CamelConfig {

    @Bean
    public SpringCamelContext camelContext(ApplicationContext applicationContext) throws Exception {
        SpringCamelContext camelContext = new SpringCamelContext(applicationContext);
        camelContext.addRoutes(new OrderRoute());
        return camelContext;
    }
}
```

Older examples use a module `camel-spring-javaconfig`. It does not exist any more.