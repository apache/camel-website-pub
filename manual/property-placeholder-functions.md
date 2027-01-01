# Property Placeholder Functions

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A [property placeholder](using-propertyplaceholder.md), such as `{{shop.name}}`, gets its value from your properties. With a function in front, such as `{{env:SHOP_NAME}}`, it gets the value from somewhere else.

## Example

This route sends orders to a server. Its name is in an environment variable, and it is `localhost` when the variable is not there:

**Java**

```java
from("direct:orders")
    .to("http://{{env:ORDER_SERVER:localhost}}/orders");
```

**XML**

```xml
<route>
    <from uri="direct:orders"/>
    <to uri="http://{{env:ORDER_SERVER:localhost}}/orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - to:
            uri: http://{{env:ORDER_SERVER:localhost}}/orders
```

It is often better to do this in `application.properties`, and to use `{{orderServer}}` in the routes:

```properties
orderServer = {{env:ORDER_SERVER:localhost}}
```

## All Functions

  
| Function | What you get | Example |
| --- | --- | --- |
| `env` | An environment variable. `shop.region` finds `SHOP_REGION`, too. | `{{env:SHOP_REGION}}` |
| `sys` | A Java system property | `{{sys:user.name}}` |
| `bean` | What a method of a bean returns. The method is public and has no parameters. | `{{bean:shop.folder}}` |
| `boolean` | `true` or `false`, from a condition with a property, see [below](#_turn_a_step_off_with_a_condition) | `{{boolean:region == 'EMEA'}}` |
| `service` | Host and port of a service, see [below](#_services) | `{{service:FOO}}` |
| `service.host`, `service.port` | Only the host, or only the port | `{{service.host:FOO}}` |
| `configmap`, `secret` | A value of a Kubernetes ConfigMap or Secret, see [below](#_kubernetes_configmaps_and_secrets) | `{{secret:mydb/password}}` |
| `configmap-binary`, `secret-binary` | The path of a file with the binary value | `{{secret-binary:tls/keystore}}` |
| `base64` | The decoded value of a property, see [Base64](../components/4.22.x/dataformats/base64-dataformat.md) | `{{base64:my.key}}` |
| `aws`, `aws-parameterstore`, `azure`, `cyberark`, `gcp`, `hashicorp`, `ibm`, `sql` | A secret from a vault, see [Secrets and Vaults](vaults.md) | `{{aws:shop/password}}` |
| `spring-config` | A value from a Spring Cloud Config server | `{{spring-config:shop.region}}` |

-   A default value comes after one more colon, such as `{{env:SHOP_REGION:EMEA}}` or `{{service:FOO:localhost:8080}}`. Without a default, Camel does not start when there is no value.
    
-   `bean` needs `camel-bean`, `base64` needs `camel-base64`, the functions for Kubernetes need `camel-kubernetes`, and those for a vault need the component of that vault.
    

> **Warning**
> Camel does not tell you when a function does not exist. `{{envv:SHOP_REGION}}` is a property with the name `envv` and the default value `SHOP_REGION`, so you get the text `SHOP_REGION`.

## Turn a Step Off with a Condition

With `boolean`, a property can turn a step off. In this example, there is no audit when `region` is `EMEA`:

**Java**

```java
from("direct:orders")
    .to("jms:queue:audit").disabled("{{boolean:region == 'EMEA'}}")
    .to("jms:queue:orders");
```

**XML**

```xml
<route>
    <from uri="direct:orders"/>
    <to uri="jms:queue:audit" disabled="{{boolean:region == 'EMEA'}}"/>
    <to uri="jms:queue:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - to:
            uri: jms:queue:audit
            disabled: "{{boolean:region == 'EMEA'}}"
        - to:
            uri: jms:queue:orders
```

The condition is in the [Simple](../components/4.22.x/languages/simple-language.md) language. The name on the left is a property.

## Services

Some platforms, such as Kubernetes, give the address of a service in two environment variables:

```bash
export FOO_SERVICE_HOST=myserver
export FOO_SERVICE_PORT=8888
```

`{{service:FOO}}` is then `myserver:8888`, and you can use it in a URI, such as `http://{{service:FOO}}/orders`.

## Kubernetes ConfigMaps and Secrets

With `camel-kubernetes`, you write the name of the ConfigMap or Secret, a slash, and the key:

```properties
drink = {{configmap:myconfig/drink:water}}

db.username = {{secret:mydb/username}}
db.password = {{secret:mydb/password}}
```

Camel looks in two places:

1.  In the files that are mounted into the pod, when you have set a mount path
    
2.  In the API server of Kubernetes
    

### From Mounted Files

Mount each ConfigMap and Secret into a folder with its name, such as `/etc/camel/secrets/mydb`. Then set the folder above it:

```properties
camel.kubernetes-config.mount-path-configmaps = /etc/camel/config
camel.kubernetes-config.mount-path-secrets = /etc/camel/secrets

# do not ask the API server
camel.kubernetes-config.client-enabled = false
```

The pod then needs no permission to read Secrets from the API server. The Java system properties `camel.k.mount-path.configmaps` and `camel.k.mount-path.secrets`, and the environment variables `CAMEL_K_MOUNT_PATH_CONFIGMAPS` and `CAMEL_K_MOUNT_PATH_SECRETS`, work, too.

### From the API Server

In a pod, there is nothing to configure: Camel uses the service account of the pod. This account must have the permission to `get` the ConfigMaps and Secrets.

On your own computer, Camel uses your `~/.kube/config`. To use another cluster, set the options of the [Kubernetes Client](https://github.com/fabric8io/kubernetes-client):

```properties
camel.kubernetes-config.client.masterUrl = https://127.0.0.1:50179/
camel.kubernetes-config.client.oauthToken = {{env:CLUSTER_TOKEN}}
```

When there is one `KubernetesClient` in the [registry](registry.md), Camel uses this one. On Quarkus, this is the one of the [Kubernetes Client extension](https://quarkus.io/guides/kubernetes-client).

### Without Kubernetes, While You Develop

In local mode, Camel gets the values from your properties. The name of the property is what comes after `configmap:` or `secret:`:

```properties
camel.kubernetes-config.local-mode = true

mydb/username = scott
mydb/password = tiger
```

Your routes do not change.

## Write Your Own Function

A function has a name, and a method that gets the text after the name. This one is used as `{{upper:hello}}`:

_Java-only: a function of your own_

```java
public class UpperFunction implements PropertiesFunction {

    @Override
    public String getName() {
        return "upper";
    }

    @Override
    public String apply(String remainder) {
        return remainder.toUpperCase();
    }
}
```

Add it before the routes are loaded:

_Java-only: add the function to Camel_

```java
public class MyConfiguration implements CamelConfiguration {

    @Override
    public void configure(CamelContext context) {
        context.getPropertiesComponent().addPropertiesFunction(new UpperFunction());
    }
}
```

-   It is not enough to have the function in the registry, such as with `@BindToRegistry`.
    
-   When the function has to open and close something, extend `ServiceSupport`, and do it in `doStart` and `doStop`.
    
-   In a Camel component, use `@PropertiesFunction("upper")` on the class and the `camel-component-maven-plugin`. Camel then finds the function by itself. See `Base64PropertiesFunction` for an example.