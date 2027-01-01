# Configuration

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Keep what differs between environments, such as host names, credentials and sizes, out of the routes. Camel reads it from the configuration of the application, in the same way on Camel Main, Spring Boot and Quarkus.

## What you can configure

  
| What | How | See |
| --- | --- | --- |
| Camel itself | `camel.main.*` options | [Camel Main](../components/4.22.x/others/main.md) for the options, and [CamelContext Auto Configuration](camelcontext-autoconfigure.md) for how they are applied |
| All endpoints of a component | `camel.component.<name>.*` options | The _Component Options_ of each [component](../components/4.22.x/index.md) |
| A data format or a language | `camel.dataformat.<name>.*` and `camel.language.<name>.*` options | [Data Formats](../components/4.22.x/dataformats/index.md) and [Languages](../components/4.22.x/languages/index.md) |
| One endpoint | The options in its URI, or the parameters in YAML | [URIs](endpoint.md) |
| A value used in the routes | A placeholder, such as `{{orderTopic}}` | [Property placeholders](using-propertyplaceholder.md) |
| Beans that components need, such as a `DataSource` | `camel.beans.*` options, or the beans of the runtime | [Property Binding](property-binding.md) and [Java Beans](camel-jbang-beans.md) |

For example, in `application.properties`:

```properties
camel.main.name = orders
camel.component.kafka.brokers = {{env:KAFKA_BROKERS:localhost:9092}}
orderTopic = orders-in
```

A route then uses the topic without knowing its name:

```yaml
- route:
    from:
      uri: kafka
      parameters:
        topic: "{{orderTopic}}"
      steps:
        - log:
            message: "${body}"
```

## Settings per environment

-   A [profile](profiles.md) (`dev`, `test` or `prod`) gives defaults that suit the environment, and its own `application-<profile>.properties` file.
    
-   Environment variables and JVM system properties override the options of the file, for example `CAMEL_COMPONENT_KAFKA_BROKERS`.
    
-   [Property placeholder functions](property-placeholder-functions.md) read a value from an environment variable, a service or a file.
    

## Secrets

Do not keep passwords and tokens in `application.properties`. Read them from a vault, such as HashiCorp Vault, a cloud secrets manager or Kubernetes Secrets, see [Configuration security using vaults](vaults.md).