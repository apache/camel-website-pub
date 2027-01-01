# Freemarker

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since1.1.0 Native since1.8.0

Transform messages using FreeMarker templates.

## What’s inside

-   [Freemarker component](../../../../components/next/freemarker-component.md), URI syntax: `freemarker:resourceUri`
    

Please refer to the above link for usage and configuration details.

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-freemarker)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-freemarker</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.

## allowContextMapAll option in native mode

The `allowContextMapAll` option is not supported in native mode as it requires reflective access to security sensitive camel core classes such as `CamelContext` & `Exchange`. This is considered a security risk and thus access to the feature is not provided by default.

## Additional Camel Quarkus configuration

## Quarkiverse Freemarker and its configuration

Camel Quarkus Freemarker uses [Quarkiverse Freemarker](https://docs.quarkiverse.io/quarkus-freemarker/dev/index.html) under the hood. This means in particular, that the `freemarker.template.Configuration` bean produced by Quarkiverse Freemarker is used by Camel Quarkus. The bean can be configured via `quarkus.freemarker.*` properties - check [Freemarker Configuration Reference](https://docs.quarkiverse.io/quarkus-freemarker/dev/index.html) for more details.

### Template locations

Template URIs without a scheme, such as `freemarker:email.ftl`, are resolved by the template loader of the Quarkiverse Freemarker `Configuration`. By default, it loads templates relative to the `freemarker/templates` directory of the application classpath. For example, the template for `freemarker:email.ftl` is loaded from `src/main/resources/freemarker/templates/email.ftl`.

To load templates from other locations, set `quarkus.freemarker.includes` and optionally `quarkus.freemarker.base-path`. When `quarkus.freemarker.base-path` is not set, templates are resolved relative to the root of the classpath. For example, to resolve `freemarker:templates/email.ftl` against `src/main/resources/templates/email.ftl`:

```properties
quarkus.freemarker.includes=templates/**
```

Templates matched by `quarkus.freemarker.includes` are embedded in the native executable automatically.

Template URIs with a scheme, such as `freemarker:classpath:templates/email.ftl` or `freemarker:file:/path/to/email.ftl`, are loaded by Camel instead. To use classpath templates that are not matched by `quarkus.freemarker.includes` in native mode, embed them in the native executable with the `quarkus.native.resources.includes` property:

```properties
quarkus.native.resources.includes=templates/*.ftl
```

More information about selecting resources for inclusion in the native executable can be found at [Embedding resource in native executable](../../user-guide/native-mode.md#embedding-resource-in-native-executable).

### Custom `Configuration`

To replace the `Configuration` bean provided by Quarkiverse Freemarker for all `freemarker` endpoints, produce your own `Configuration` bean without a qualifier.

To use a custom `Configuration` for some endpoints only, give the bean an `@Identifier` qualifier, and reference it by name with the `configuration` endpoint option. A bean annotated with `@Named` alone also has the `@Default` qualifier, and would replace the Quarkiverse Freemarker `Configuration` for all endpoints.

The `quarkus.freemarker.*` properties do not apply to a custom `Configuration`. Set its template loader yourself, and embed the templates it loads in the native executable with the `quarkus.native.resources.includes` property, unless they are matched by `quarkus.freemarker.includes`.

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;
import freemarker.cache.ClassTemplateLoader;
import freemarker.template.Configuration;
import io.smallrye.common.annotation.Identifier;
import org.apache.camel.builder.RouteBuilder;

@ApplicationScoped
public class MyRoutes extends RouteBuilder {

    @Produces
    @ApplicationScoped
    @Identifier("myFreemarkerConfig")
    Configuration produceFreemarkerConfig() {
        // Use the Configuration.VERSION_* constant appropriate for your FreeMarker version
        Configuration result = new Configuration(Configuration.VERSION_2_3_35);
        result.setTemplateLoader(new ClassTemplateLoader(Thread.currentThread().getContextClassLoader(), "freemarker/templates"));
        ...
        return result;
    }

    @Override
    public void configure() {
        from("direct:example")
            .to("freemarker:email.ftl?configuration=#myFreemarkerConfig");

    }
}
```