# Camel Main

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel Main runs Camel standalone: a JAR that you start with `java -jar`, without Spring Boot or Quarkus. It starts Camel, finds your routes, reads `application.properties`, and stops Camel in an orderly way when the JVM ends.

Choose it for a small application with few dependencies, or when you want no other framework. [Runtimes and Deployment](runtimes-and-deployment.md) compares it with Spring Boot and Quarkus. The [Camel CLI](camel-jbang.md) runs on Camel Main as well, so what is on this page also applies to routes that you run with `camel run`.

## A Complete Application

The Camel CLI creates a project, from a new route or from the files that you have:

```bash
camel init hello.camel.yaml
camel export hello.camel.yaml --runtime=camel-main --gav=com.acme:myapp:1.0 --dir=myapp
```

An application has these parts:

 
| File | What it is for |
| --- | --- |
| `pom.xml` | `camel-main`, a DSL such as `camel-yaml-dsl`, and the components of the routes |
| `src/main/java/com/acme/MyApplication.java` | The main class |
| `src/main/java/com/acme/*.java` | Routes in Java, configuration classes and beans, which Camel finds |
| `src/main/resources/camel/*.yaml` or `*.xml` | Routes in YAML and XML, which Camel finds |
| `src/main/resources/application.properties` | The configuration |

The main class is always the same:

_Java-only: the main class_

```java
package com.acme;

import org.apache.camel.main.Main;

public class MyApplication {

    public static void main(String[] args) throws Exception {
        Main main = new Main(MyApplication.class);
        main.run(args);
    }
}
```

`run` blocks until the application is stopped, for example with `ctrl` + `c`. The class in the constructor tells Camel in which package your code is.

## What Camel Finds

![What Camel Main does when it starts: 1 the properties from files, system properties and environment variables, 2 the camel.main options, 3 the beans of camel.beans, 4 your classes found by package scan and then their configure method, 5 the options of components, 6 the routes in Java, YAML and XML, 7 it runs until it is stopped or the work is done](_images/camel-main-start.svg)

When it starts, Camel Main looks in the package of the main class, and in the packages below it, for these classes:

 
| Class | What happens |
| --- | --- |
| `RouteBuilder` | Its routes are added |
| `CamelConfiguration`, or a class with `@Configuration` | See [Configuration Classes](#_configuration_classes) |
| A class with `@BindToRegistry` | An instance is a bean, with the name in the annotation |
| A class with `@Converter` | A [type converter](type-converter.md) |

It also loads the routes in YAML and XML from the folders `camel`, `camel-template` and `camel-rest` of the classpath.

 
| Option | What it does |
| --- | --- |
| `camel.main.basePackageScan` | The package to start from, instead of the one of the main class |
| `camel.main.basePackageScanEnabled` | `false` turns the scan of the classes off. Then name the classes in `camel.main.routesBuilderClasses` and `camel.main.configurationClasses` |
| `camel.main.routesIncludePattern` | Where the YAML and XML routes are, such as `classpath:camel/*,file:/etc/myapp/routes/*` |
| `camel.main.javaRoutesIncludePattern`, `camel.main.javaRoutesExcludePattern` | Take only some of the `RouteBuilder` classes |

## Where Properties Are Loaded From

By default, Camel Main loads `application.properties` from the classpath. The file is optional: the default location is `classpath:application.properties;optional=true`.

When a profile is set, Camel Main also loads `application-<profile>.properties` from the classpath, if it exists. Camel Main takes the profile from the first of these that is set:

-   the JVM system property `camel.main.profile`, or the OS environment variable `CAMEL_MAIN_PROFILE`
    
-   the profile set in Java, such as `main.configure().withProfile("dev")`, or the `-profile` argument of `Main`
    
-   `camel.main.profile` in `application.properties`
    

To load the properties from other locations, set the locations in one of these ways, which are checked in this order:

-   the `-pl` (or `-propertiesLocation`) argument of `Main`, or `main.setPropertyPlaceholderLocations(...)` in Java
    
-   the JVM system property `camel.main.property-placeholder-location`, or the OS environment variable `CAMEL_MAIN_PROPERTY_PLACEHOLDER_LOCATION`
    

The `Main` arguments only apply when the application passes them on with `main.run(args)`. These locations replace the default locations, including the profile file. To still load `application.properties`, add it to the list:

```bash
java -jar myapp.jar -pl classpath:application.properties,file:/etc/myapp/myapp.properties
```

Separate multiple locations with a comma. A location without a prefix is on the classpath; use `file:` for a file on the file system. Add `;optional=true` to a location to ignore it when the file does not exist. The files must use the `.properties` syntax: Camel Main does not read `application.yaml`.

When the same key is in more than one location, the value from the first location wins. So the values in the profile file win over the values in `application.properties`.

JVM system properties and OS environment variables override the values from the files. The values from the files override what you set in Java, with `main.configure()` or with an argument of `Main` such as `-duration`.

For more ways to add properties, see the `camel.main.fileConfigurations` and `camel.main.cloudPropertiesLocation` options in [Camel Main Options](../components/4.22.x/others/main.md).

## Configuration Classes

A configuration class is Java code that runs before the routes are loaded. Use it to create beans, and to change the `CamelContext`:

_Java-only: a configuration class of Camel Main_

```java
public class MyConfiguration implements CamelConfiguration {

    @BindToRegistry
    public DataSource ordersDatabase(@PropertyInject("db.url") String url) {
        PGSimpleDataSource ds = new PGSimpleDataSource();
        ds.setUrl(url);
        return ds;
    }

    @Override
    public void configure(CamelContext camelContext) throws Exception {
        // optional: any other configuration
        camelContext.getGlobalOptions().put("region", "eu");
    }
}
```

The method name is the name of the bean, here `ordersDatabase`. `@BindToRegistry("orders")` gives it another name.

When you only need the beans, the annotation `org.apache.camel.Configuration` on the class is enough, and the class does not need to implement `CamelConfiguration`. This is like `@Configuration` and `@Bean` of Spring Boot. The method `configure` is only called on a class that implements `CamelConfiguration`.

## Beans in application.properties

You can also create beans without Java code. This is a `DataSource`, which the SQL component uses:

```properties
camel.beans.myDS = #class:org.postgresql.ds.PGSimpleDataSource
camel.beans.myDS.url = jdbc:postgresql://localhost:5432/orders
camel.beans.myDS.user = {{env:DB_USER}}
camel.beans.myDS.password = {{env:DB_PASSWORD}}

camel.component.sql.dataSource = #bean:myDS
```

The name after `camel.beans.` is the name of the bean in the [Registry](registry.md).

### Creating the bean

 
| The class has | Write |
| --- | --- |
| A constructor without arguments | `#class:com.acme.MyBean` |
| A constructor with arguments | `#class:com.acme.MyBean("Hello World", true, 123)` |
| A static method that creates it | `#class:com.acme.MyBean#create("Hello World", true, 123)` |
| A builder | `#class:com.acme.MyBean`, see below |

A class without a public no-arg constructor, but with a public static method `builder()` or `newBuilder()`, is created with its builder. The options are then the methods of the builder. Many libraries have such classes, such as LangChain4j, Spring AI and the AWS SDK, and all classes with `@Builder` of Lombok:

```properties
camel.beans.chatModel = #class:dev.langchain4j.model.ollama.OllamaChatModel
camel.beans.chatModel.baseUrl = http://localhost:11434
camel.beans.chatModel.modelName = qwen2.5
camel.beans.chatModel.timeout = 2m
```

When the builder is a separate class, or has several methods that return the type, declare the bean in YAML or XML with `builderClass` and `builderMethod`, see the [YAML DSL](../components/4.22.x/others/yaml-dsl.md).

### Setting its options

 
| Write | What it does |
| --- | --- |
| `camel.beans.foo.company = Acme` | Sets the option, and converts the text to its type |
| `camel.beans.foo.country.iso = US` | Sets an option of the object in the option `country`. Camel creates this object when there is none |
| `camel.beans.foo.dataSource = #bean:myDS` | Another bean, by its name |
| `camel.beans.foo.dataSource = #type:javax.sql.DataSource` | The only bean of this type |
| `camel.beans.foo.dataSource = #autowired` | The only bean of the type that the option has |
| `camel.beans.foo.?company = Acme` | Sets the option when the class has it. Without the `?`, Camel does not start when there is no such option |
| `camel.beans.foo.company = {{?companyName}}` | Sets the option when the property `companyName` exists |
| `camel.beans.foo.company = {{?companyName:Acme}}` | The same, with a default value |

`#bean`, `#type` and `#autowired` also work for the options of a component, such as `camel.component.sql.dataSource`.

> **Note**
> Camel creates these beans first, before it looks for your classes. They can refer to each other, in any order in the file, but not to a bean of a configuration class or a class with `@BindToRegistry`. The other way round works.

### Maps and lists

A name with brackets is a `Map`, or a `List` when the keys are 0, 1, 2 and so on. Put quotes around a key that has dots:

```properties
camel.beans.prices[food] = 12
camel.beans.prices[cheese] = 7

camel.beans.ldapserver['java.naming.provider.url'] = ldaps://ldap.local:636
camel.beans.ldapserver['java.naming.security.principal'] = scott

camel.beans.projects[0] = Camel
camel.beans.projects[1] = Kafka
```

The `Map` is a `LinkedHashMap`. For another class, name it first: `camel.beans.prices = #class:com.acme.MyMap`.

## Running and Packaging

 
| You want | Do |
| --- | --- |
| To run it while you develop | `mvn camel:run`, or `mvn camel:dev` to reload changed routes, with the [Camel Maven Plugin](camel-maven-plugin.md) |
| One JAR with everything in it | `mvn package` with the `camel-repackager-maven-plugin`, which an exported project has. Then `java -jar target/myapp-1.0.jar` |
| A container image | The `Dockerfile` in `src/main/docker` of an exported project |
| Kubernetes | [Kubernetes with the Camel CLI](camel-jbang-kubernetes.md) |

In the one JAR that an exported project makes, the libraries are JAR files inside the JAR. The main class of such a project therefore uses `org.apache.camel.main.fatjar.Main` instead of `org.apache.camel.main.Main`. It finds the classes in there, and is the same otherwise.

### Arguments

When the main class passes its arguments on with `main.run(args)`, the application takes these:

 
| Argument | What it does |
| --- | --- |
| `-profile dev` | Uses this [profile](profiles.md) |
| `-pl file:/etc/myapp.properties` | Loads the properties from here, see [Where Properties Are Loaded From](#_where_properties_are_loaded_from) |
| `-duration 60` | Stops after this many seconds, see [Running Until the Work Is Done](#_running_until_the_work_is_done) |
| `-durationIdle 10` | Stops when nothing happened for this many seconds |
| `-durationMaxMessages 100` | Stops after this many messages |
| `-exitcode 1` | The exit code when one of these limits is hit |
| `-help` | Lists all arguments |

`application.properties` wins over an argument: `-duration 60` does nothing when the file has `camel.main.durationMaxSeconds`. To set any option from outside, use a system property or an environment variable:

```bash
java -Dcamel.main.name=orders -jar myapp.jar
CAMEL_MAIN_NAME=orders java -jar myapp.jar
```

## Running Until the Work Is Done

`Main.run()` starts Camel and blocks until Camel is stopped, for example when the JVM is terminated. `Main.start()` starts Camel and returns right away. Your own code then decides when to call `stop()`.

A batch job that must stop when its work is done can use `run()` with one of these options:

 
| Option | Description |
| --- | --- |
| `camel.main.durationMaxSeconds` | Stop after this many seconds. |
| `camel.main.durationMaxIdleSeconds` | Stop when Camel has been idle for this many seconds: no message was created, completed or failed, and no message is inflight. |
| `camel.main.durationMaxMessages` | Stop after this many messages are done (completed or failed). |
| `camel.main.durationMaxAction` | What to do when a limit is hit: `shutdown` (the default) stops Camel and the JVM, and `stop` only stops the routes. |

For example, to import the files in a directory and stop when there have been no new files for 10 seconds:

```properties
camel.main.durationMaxIdleSeconds = 10
```

`camel.main.duration` is an alias of `durationMaxSeconds` that accepts a time unit, such as `5m`. `camel.main.durationHitExitCode` sets the exit code of the JVM when a limit is hit.

These options apply to the whole application. To stop or suspend one route after a number of messages or seconds, use a `DurationRoutePolicy` on that route. It has no idle timeout:

```java
DurationRoutePolicy policy = new DurationRoutePolicy();
policy.setMaxMessages(100);
policy.setAction(DurationRoutePolicy.Action.STOP_ROUTE);

from("file:inbox").routeId("import").routePolicy(policy)
    .to("log:import");
```

A polling consumer, such as the [File](../components/4.22.x/file-component.md) component, can tell the route that there is nothing to poll: with `sendEmptyMessageWhenIdle=true` it sends a message without a body when a poll finds nothing. The route can then stop itself, for example with the [Control Bus](../components/4.22.x/controlbus-component.md) (`controlbus:route?routeId=current&action=stop`).

## See Also

-   [Camel Main Options](../components/4.22.x/others/main.md): all the options
    
-   [Configuration](configuration.md) and [Profiles](profiles.md)
    
-   [Embedded HTTP server](../components/4.22.x/others/platform-http-main.md) and [management server](management-http-server.md), with health checks and metrics
    
-   [Testing](../components/4.22.x/others/test-main-junit6.md) with `CamelMainTestSupport`
    
-   [Going to Production](production.md)
    
-   [Camel Examples](https://github.com/apache/camel-examples), with examples that run on Camel Main