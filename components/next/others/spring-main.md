# Spring Main

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 3.2**

This module is used for running classic Spring XML (not Spring Boot) via a main class extended from `camel-main`.

## Running Camel with Spring Main

The `org.apache.camel.spring.Main` class creates a Spring `ApplicationContext` from Spring XML files, and starts the `CamelContext` defined in them. It keeps running until the JVM is stopped.

Add `camel-spring-main` as dependency, and `camel-spring-xml` when the XML files use `<camelContext>`.

By default, `Main` loads all the `META-INF/spring/*.xml` files from the classpath. You can run it from your own main class:

```java
import org.apache.camel.spring.Main;

public class MyApplication {

    public static void main(String[] args) throws Exception {
        Main main = new Main();
        main.setApplicationContextUri("META-INF/spring/my-camel.xml");
        main.run(args);
    }
}
```

You can also run `org.apache.camel.spring.Main` directly, for example with the `exec-maven-plugin`:

```bash
mvn compile exec:java -Dexec.mainClass=org.apache.camel.spring.Main
```

`Main` has these command line options, among others:

 
| Option | Description |
| --- | --- |
| `-ac` or `-applicationContext` | The Spring XML files to load from the classpath, separated by `;`. The default is `META-INF/spring/*.xml`. |
| `-fa` or `-fileApplicationContext` | The Spring XML files to load from the file system, separated by `;`. |
| `-d` or `-duration` | Run for this number of seconds, then stop. |
| `-h` or `-help` | List all the options. |

The `mvn camel:run` goal of the [Camel Maven Plugin](../../../manual/camel-maven-plugin.md) also runs `org.apache.camel.spring.Main`, unless you set its `mainClass` option or `camel-kamelet-main` is on the classpath. Set `-Dcamel.applicationContextUri` to load other Spring XML files.

### Using an existing ApplicationContext

`Main` creates the Spring `ApplicationContext` itself. To use one that you created, set it with `setApplicationContext`. `Main` then starts it, and closes it when `Main` stops:

```java
ClassPathXmlApplicationContext context = new ClassPathXmlApplicationContext("META-INF/spring/my-camel.xml");

Main main = new Main();
main.setApplicationContext(context);
main.run(args);
```

`Main` starts the context but does not refresh it, so give it a refreshed context. To add property sources before the beans and routes are created, such as the command line arguments, create the context without refreshing it, add the property sources, and then refresh it. Call `main.run()` without these arguments: `Main` does not run when it gets an option that it does not know, it prints `Unknown option` and its help instead:

```java
ClassPathXmlApplicationContext context
        = new ClassPathXmlApplicationContext(new String[] { "META-INF/spring/my-camel.xml" }, false);
context.getEnvironment().getPropertySources().addFirst(new SimpleCommandLinePropertySource(args));
context.refresh();

Main main = new Main();
main.setApplicationContext(context);
main.run();
```

When `Main` creates the context, it can give it a parent context that holds shared beans. Set the parent with `setParentApplicationContext`, or with `setParentApplicationContextUri` for a Spring XML file on the classpath. The XML files of `Main` can then refer to the beans of the parent.

### More than one CamelContext

`Main` runs one `CamelContext`. When the XML files define more than one, `Main` fails with `Multiple CamelContext detected. Set allowMultipleCamelContexts=true to allow multiple CamelContexts`. With `main.setAllowMultipleCamelContexts(true)`, `Main` uses the first `CamelContext` it finds.