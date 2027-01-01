# Shiro

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since1.2.0 Native since1.2.0

Security using Shiro

## What’s inside

-   [Shiro](../../../../components/next/others/shiro.md)
    

Please refer to the above link for usage and configuration details.

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-shiro)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-shiro</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.

## Usage

### Shiro in native mode

#### INI configuration files

Shiro INI files read from the classpath must be added to the native application image. To do this, add the `quarkus.native.resources.includes` configuration property to `application.properties`. For example:

```properties
quarkus.native.resources.includes=config/securityConfig.ini
```

More information about selecting resources for inclusion in the native executable can be found at [Embedding resources in native executable](../../user-guide/native-mode.md#embedding-resource-in-native-executable).

#### Custom classes in the INI `[main]` section

Shiro classes referenced in the INI `[main]` section are registered for reflection automatically. Any other classes referenced there, such as custom realms or credentials matchers, must be registered for reflection.

This can be achieved with the `@RegisterForReflection` annotation or with configuration property `quarkus.camel.native.reflection.include-patterns`. For example:

```java
@RegisterForReflection
public class MyRealm extends AuthorizingRealm {
    ...
}
```

Refer to the [Native mode](../../user-guide/native-mode.md#reflection) user guide for more information.