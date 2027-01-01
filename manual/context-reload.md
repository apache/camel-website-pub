# Context Reload

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A password in a vault changes, and your application still has the old one. With a context reload, Camel reads its properties and secrets again, gives the new values to the components, and starts the routes again. The application keeps running.

Most often, you do not call it yourself: Camel does it when a secret changes in AWS, Azure, Google or another vault. See [When a secret changes](vaults.md#_when_a_secret_changes) for how to turn this on.

## Example

Here, the Kafka component gets its login from AWS Secrets Manager:

```properties
camel.main.context-reload-enabled = true
camel.component.kafka.saslJaasConfig = {{aws:broker-credentials}}
```

When a reload is triggered, the log shows what has started it:

```text
Reloading CamelContext (shop) triggered by: Camel CLI
```

Without Camel Main, Spring Boot or Quarkus, add the service to your `CamelContext`:

_Java-only: context reload in your own CamelContext_

```java
context.addService(new DefaultContextReloadStrategy());
```

## What Gets the New Value

Camel does this, in this order:

1.  It reads the [properties](using-propertyplaceholder.md) again, from the files and the vaults.
    
2.  It sets the options of the components again that have a placeholder in `application.properties`, such as the Kafka login above. This needs Camel Main, Spring Boot or Quarkus.
    
3.  It tells the components and beans that want to know about it. See [below](#_re_authenticating_on_rotated_secrets).
    
4.  It starts all [routes](routes.md) again, so each `{{key}}` in them gets its new value.
    

These do **not** change:

-   **The steps of a route.** To run another version of a route file, use [Route Reload](route-reload.md).
    
-   **Your other beans**, such as a connection pool with a password. They keep the old password, unless they implement `SecretRotationAware`.
    

## Starting a Reload Yourself

 
| From | How |
| --- | --- |
| Camel CLI | `camel cmd reload shop`, where `shop` is the name or the process id of the integration |
| HTTP | `curl "http://localhost:8080/q/dev/reload?reload=true&wait=true"`, when the [Developer Console](camel-console.md) is on. Without the parameters, you see how many reloads worked and failed |
| JMX | The operation `onReload` of the MBean `DefaultContextReloadStrategy`, in the group `services` |
| Java | The code below |

_Java-only: start a context reload_

```java
ContextReloadStrategy reload = context.hasService(ContextReloadStrategy.class);
if (reload != null) {
    reload.onReload("the new password is there");
}
```

Two reloads never run at the same time: the second one waits. The messages that are in the routes are finished first, as in a [graceful shutdown](graceful-shutdown.md).

## A Connection That Needs a New Login

A component or a bean that has logged in once, such as a connection pool, goes on with its old password. To log in again, implement `SecretRotationAware`:

_Java-only: a bean that logs in again when a secret has changed_

```java
public class ShopClient implements SecretRotationAware, CamelContextAware {

    private CamelContext camelContext;

    @Override
    public void onSecretRotation(Object source) throws Exception {
        String password = camelContext.resolvePropertyPlaceholders("{{shop.password}}");
        // connect with the new password
    }

    @Override
    public CamelContext getCamelContext() {
        return camelContext;
    }

    @Override
    public void setCamelContext(CamelContext camelContext) {
        this.camelContext = camelContext;
    }
}
```

Camel finds the bean by its type in the [Registry](registry.md), and calls it before the routes start again. Note:

-   Ask Camel for the value, as above. A field with `@PropertyInject` keeps the old one.
    
-   You are not told which secret has changed.
    
-   Be quick, because the reload waits.
    
-   An exception is logged, and the reload goes on. When the application must not go on with the old login, throw a `SecretRotationException`. Then the routes still start again, but the reload counts as failed.
    

## See Also

-   [Secrets and Vaults](vaults.md)
    
-   [Route Reload](route-reload.md), which runs the new version of a route file while you develop