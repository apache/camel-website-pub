# Starter Configuration

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Clear and accessible configuration is a crucial part of any application. Camel [starters](list.md) (Components, Data Formats, Languages) fully support Spring Boot’s [external configuration](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.external-config) mechanism. We’ve also added the possibility to configure them through Spring [Beans](https://docs.spring.io/spring-framework/docs/current/reference/html/core.html#beans-definition) for more complex uses cases.

## Using External Configuration

Internally, every [starter](list.md) is configured through Spring Boot’s [ConfigurationProperties](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.external-config.typesafe-configuration-properties.java-bean-binding). Each configuration parameter can be set in various [ways](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.external-config) (`application.[properties|json|yaml]` files, command line arguments, environments variables etc…​). Parameters have the form of `camel.[component|language|dataformat].[name].[parameter]`

For example to configure the URL of the MQTT5 broker you can set:

```none
camel.component.paho-mqtt5.broker-url=tcp://localhost:61616
```

Or to configure the `delimeter` of the CSV dataformat to be a semicolon(;) you can set:

```none
camel.dataformat.csv.delimiter=;
```

Camel will use it’s [TypeConverter](spring-boot.md#typeconverter) mechanism when setting properties to the desired type.

The parameters of a starter are applied to every instance of its class, whatever the name it is registered with (for example `camel.component.http.*` also configures the `https` component, and `camel.component.mail.*` the `smtp` and `imap` components), and to the instances of its subclasses, such as a subclass written in the application. A subclass that is a Camel component, data format or language of its own only gets the parameters of its own starter: `AMQPComponent` extends `JmsComponent`, but the `amqp` component is configured by `camel.component.amqp.*` only, not by `camel.component.jms.*`. The same holds, for example, for `activemq` and `activemq6` (which extend `jms`), `ftps` (`ftp`), `xslt-saxon` (`xslt`), the `soap` data format (`jaxb`) and the `file` language (`simple`).

You can refer to beans in the Registry using the `#bean:name`:

```none
camel.component.jms.transactionManager=#bean:myjtaTransactionManager
```

The `Bean` would be typically created in Java:

```java
@Bean("myjtaTransactionManager")
public JmsTransactionManager myjtaTransactionManager(PooledConnectionFactory pool) {
    JmsTransactionManager manager = new JmsTransactionManager(pool);
    manager.setDefaultTimeout(45);
    return manager;
}
```

Beans can also be created in [configuration files](../../components/4.22.x/others/main.md#_specifying_custom_beans) but it isn’t recommended for complex use cases.

## Using Beans

Starters can also be created and configured via Spring [Beans](https://docs.spring.io/spring-framework/docs/current/reference/html/core.html#beans-definition). Before creating a starter (Component, Dataformat, Language), Camel will first lookup it up in the Registry by it’s name if it already exists. For example to configure a Kafka component:

```java
@Bean("kafka")
public KafkaComponent kafka(KafkaConfiguration kafkaconfiguration){
    return ComponentsBuilderFactory.kafka()
                        .brokers("{{kafka.host}}:{{kafka.port}}")
                        .build();
}
```

The `Bean` name has to be equal to that of the Component, Dataformat or Language your are configuring. If the `Bean` name isn’t specified in the annotation it will be set to the method name.

External configuration is still applied on top of such a `Bean`: every `camel.[component|language|dataformat].[name].[parameter]` that is set in the external configuration is copied onto it. A parameter that is not set in the external configuration is left alone, so a value set on the `Bean` in Java is kept, even when it differs from the documented default of that parameter.

Camel also detects values that were assigned programmatically in Java directly to the generated `@ConfigurationProperties` class (for example, in an auto-configuration class that calls `cfg.setRequestTimeout(30000L)` before returning the bean). Such a value is copied to the target component even when it was not bound from external configuration, provided it differs from the class’s default value. This allows Spring Boot auto-configuration classes to programmatically set component options that are then correctly propagated to the component.

> **Note**
> A programmatic assignment that equals the class default (for example `cfg.setSkipRequestHeaders(false)` on a configuration class that already defaults `skipRequestHeaders` to `false`) is not detected as a programmatic assignment and is therefore not copied. If that is not the desired behaviour, set the option explicitly in the external configuration instead.

Typical Camel Spring Boot projects will use a combination of external configuration and Beans to configure their application. For more complete examples on how to configure your Camel Spring Boot project, you can refer to our example [repository](https://github.com/apache/camel-spring-boot-examples).

All contributions are welcome!