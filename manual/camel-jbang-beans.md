# Camel CLI - Java Beans

A route often calls Java code: a bean with a method to call, a processor, a type converter, or a class that configures a component. With the Camel CLI, you give the `.java` files to `camel run` next to the routes, and the CLI compiles them at startup, without a Maven project. Utility classes and POJOs work too.

```java
import org.apache.camel.BindToRegistry;

@BindToRegistry("greeter")
public class Greeter {

    public String greet(String name) {
        return "Hello " + name;
    }
}
```

```yaml
- route:
    from:
      uri: timer
      parameters:
        timerName: tick
        period: "2000"
      steps:
        - setBody:
            expression:
              constant:
                expression: Camel
        - bean:
            ref: greeter
            method: greet
        - log:
            message: "${body}"
```

```bash
camel run greet.camel.yaml Greeter.java
```

The route logs `Hello Camel` every two seconds. In dev mode (`--dev`), a saved Java file is compiled again.

With the default runtime, the integration runs on Camel Main, without a Spring Boot or Quarkus container. Still, the CLI understands the dependency injection annotations of all three: Camel, Spring Boot and Quarkus. So a bean written for a Spring Boot or Quarkus project runs with `camel run` as it is, and `camel export` takes it into such a project.

## Dependency injection annotations

   
| To | Camel | Spring Boot | Quarkus |
| --- | --- | --- | --- |
| Register an instance of a class in the [Registry](registry.md) | `@BindToRegistry` on the class | `@Component` or `@Service` on the class | `@ApplicationScoped` or `@Singleton` on the class (`@Named` sets the bean id) |
| Create a bean with a method | `@BindToRegistry` on the method | `@Bean` on the method | `@Produces` on the method (`@Named` sets the bean id) |
| Inject a bean into a field | `@BeanInject` | `@Autowired` (`@Qualifier` sets the bean id) | `@Inject` (`@Named` sets the bean id) |
| Inject a [property placeholder](using-propertyplaceholder.md) value into a field | `@PropertyInject` | `@Value` | `@ConfigProperty` |
| Run setup code at startup | `@Configuration` on the class |  |  |
| Register [type converters](type-converter.md) | `@Converter` on the class |  |  |

The Spring and Jakarta (Quarkus) annotations work without a Spring or Quarkus container: the Camel CLI handles them, and the beans go into the Camel registry.

> **Important**
> `@BeanInject` can reference beans annotated with `@BindToRegistry`, but the dependency must be registered before the dependent bean.

> **Tip**
> When beans of annotations fail with class loading errors, `camel run --lazy-bean` creates the beans of `@BindToRegistry`, `@Bean` and `@Produces` methods when they are first looked up, instead of at startup. Beans in a JAR that `camel run` downloads, such as one given with `--dep`, are found only with `--package-scan-jars`.

## Using Groovy source files

A bean can be a Groovy source file instead of a Java one. The CLI adds `camel-groovy` and compiles the `.groovy` files given to `camel run`, and the class-level annotations above (`@BindToRegistry`, `@Converter`, and the Spring and Quarkus equivalents) work the same as in a Java file:

```groovy
import org.apache.camel.BindToRegistry
import org.apache.camel.Exchange
import org.apache.camel.spi.SimpleFunction

@BindToRegistry("mask-email-function")
class MaskEmailFunction implements SimpleFunction {

    String getName() { 'maskEmail' }

    Object apply(Exchange exchange, Object input) {
        def email = input.toString().trim()
        int at = email.indexOf('@')
        if (at <= 0 || at == email.length() - 1) return '***'
        return email[0] + '***' + email.substring(at)
    }
}
```

```bash
camel run route.camel.yaml MaskEmailFunction.groovy --dev
```

In dev mode a saved `.groovy` file is recompiled and its beans are bound again, so the change takes effect without a restart. See [Simple Advanced Features](../components/4.22.x/languages/simple-advanced.md) for using this as a custom simple function.

> **Note**
> A `.groovy` file is compiled after the beans of the YAML and XML files have been created, so a `- beans:` entry cannot refer to a Groovy class by its `type`; use `@BindToRegistry` on the class instead, or create the bean with an inline Groovy `script` in the `- beans:` entry.

> **Note**
> The Camel annotations (`@BindToRegistry`, `@Configuration`, `@Converter`) on a `.groovy` file keep working in a project created with `camel export`, as the Groovy compiler in camel-groovy handles them itself in every runtime; the Spring and Quarkus annotations are handled by the Camel CLI only. The bean lives in Camel’s registry, not in the Spring or CDI container.

## Defining beans in XML DSL

When using [XML DSL](../components/4.22.x/others/java-xml-io-dsl.md), you can declare beans that are added to the [Registry](registry.md):

```xml
<camel>

    <bean name="beanFromMap" type="com.acme.MyBean">
        <properties>
            <property key="foo" value="bar" />
        </properties>
    </bean>

</camel>
```

Properties can use nested `<property>` elements or dotted notation:

```xml
<camel>

    <!-- nested properties style -->
    <bean name="beanFromMap" type="com.acme.MyBean">
        <properties>
            <property key="field1" value="f1_p" />
            <property key="nested">
                <properties>
                    <property key="field1" value="nf1_p" />
                </properties>
            </property>
        </properties>
    </bean>

    <!-- dotted properties style -->
    <bean name="beanFromProps" type="com.acme.MyBean">
        <properties>
            <property key="field1" value="f1_p" />
            <property key="nested.field1" value="nf1_p" />
        </properties>
    </bean>

</camel>
```

### Customizing Camel internals

You can register beans that affect `CamelContext` configuration. For example, to replace the default UUID generator:

```xml
<camel>

    <bean name="customUUIDGenerator" type="org.apache.camel.support.ShortUuidGenerator"/>

</camel>
```

Camel looks up known SPI types (like `UuidGenerator`) in the Registry and uses them automatically.

> **Note**
> Spring Beans XML (`<beans xmlns="http://www.springframework.org/schema/beans">`) inside Camel XML DSL is no longer supported (removed in Camel 4.25). Declare the beans with `<bean>` as shown above.