# CamelContext Auto Configuration

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

You can change the [CamelContext](camelcontext.md) without code that creates it. Camel Main, the Camel CLI, Spring Boot and Quarkus do two things when they start:

1.  They set the options from `application.properties`, such as `camel.main.name`.
    
2.  They look in the [Registry](registry.md) for beans of certain types, and use them as a service of the CamelContext.
    

## Options in Properties

```properties
camel.main.name = orders
camel.main.shutdownTimeout = 20
camel.main.streamCachingSpoolEnabled = true
```

There are more than 100, see the [options of Camel Main](../components/4.22.x/others/main.md). They have the same names on Spring Boot. Only a few options of Spring Boot itself start with `camel.springboot.`. For the sources of the properties, and which one wins, see [Configuration](configuration.md).

## A Service as a Bean

This class makes short ids for the exchanges, such as `shop-1`:

_Java-only: a custom UuidGenerator_

```java
import java.util.concurrent.atomic.AtomicLong;

import org.apache.camel.spi.UuidGenerator;

public class OrderIds implements UuidGenerator {

    private final AtomicLong counter = new AtomicLong();

    @Override
    public String generateUuid() {
        return "shop-" + counter.incrementAndGet();
    }
}
```

Camel uses it when there is a bean of this type. The name of the bean does not matter:

**YAML**

```yaml
- beans:
    - name: orderIds
      type: com.example.OrderIds
```

**Spring Boot**

```java
@Bean
public UuidGenerator orderIds() {
    return new OrderIds();
}
```

**Camel Main**

```java
Main main = new Main(MyApplication.class);
main.bind("orderIds", new OrderIds());
main.run(args);
```

On Quarkus, use a CDI bean, see [Camel Quarkus](/camel-quarkus/latest/).

### When the Bean Is Not Used

Camel does not log anything in these cases:

-   **`@BindToRegistry` and `camel.beans` with Camel Main and the Camel CLI.** Camel looks for the services before it creates these beans. Only the types `RoutePolicyFactory`, `EventNotifier`, `InterceptStrategy`, `LifecycleStrategy` and `ModelLifecycleStrategy` are found later too, and [type converters](type-converter.md#_writing_your_own_type_converters) with the annotation `@Converter` on the class. For the others, use one of the ways above, or set the service in a [`CamelConfiguration`](camelcontext.md#_how_to_configure_it) class.
    
-   **Two beans of a type that allows only one**, such as two `UuidGenerator` beans. Camel then uses none of them, and keeps the default.
    

## Services with One Bean

 
| Type of the bean | What it does |
| --- | --- |
| `AsyncProcessorAwaitManager` | A custom async processor await manager |
| `BacklogDebugger` | A custom [backlog debugger](backlog-debugger.md) |
| `BacklogTracer` | A custom backlog tracer |
| `CliConnectorFactory` | A custom connector for the [Camel CLI](camel-jbang.md) |
| `ClassResolver` | A custom class resolver. This is only necessary if you run Camel on a special application server to deal with classloading. |
| `Debugger` | A custom [debugger](debugger.md) |
| `DevConsoleRegistry` | A custom registry of [dev consoles](camel-console.md) |
| `EndpointServiceRegistry` | A custom registry of the services (such as hosts and ports) that endpoints use |
| `EventFactory` | A custom factory for the events of an [event notifier](event-notifier.md) |
| `ExchangeFactory` | A custom [exchange factory](exchange-pooling.md) |
| `ExecutorServiceManager` | A custom [thread pool manager](threading-model.md) |
| `GlobalSSLContextParametersSupplier` | A custom supplier for [JSSE (Java Security)](camel-configuration-utilities.md) |
| `FactoryFinderResolver` | A custom factory finder resolver. This is only necessary if you run Camel on a special application server to deal with classloading. |
| `HealthCheckRegistry` | A custom [health check registry](health-check.md) |
| `InflightRepository` | A custom in flight repository |
| `ManagementObjectNameStrategy` | A custom JMX MBean object naming |
| `ManagementStrategy` | A custom JMX management strategy |
| `MessageHistoryFactory` | A custom factory for [message history](../components/4.22.x/eips/message-history.md) |
| `ModelJAXBContextFactory` | A custom `JAXBContext` factory (only needed if you run Camel on a special application server to deal with JAXB classloading) |
| `NodeIdFactory` | A custom factory for creating auto generated node ids |
| `ProcessorFactory` | A custom factory for creating [EIP](../components/4.22.x/eips/enterprise-integration-patterns.md) processors |
| `PropertiesComponent` | A custom properties component |
| `ReactiveExecutor` | A custom reactive engine in the Camel routing engine |
| `RouteController` | A custom [route controller](route-controller.md) |
| `RuntimeEndpointRegistry` | A custom runtime [endpoint](endpoint.md) registry |
| `ShutdownStrategy` | A custom [shutdown strategy](graceful-shutdown.md) |
| `StartupStepRecorder` | A custom startup recorder |
| `ThreadPoolFactory` | A custom [thread pool factory](threading-model.md) |
| `UnitOfWorkFactory` | A custom unit of work factory |
| `UuidGenerator` | The [ids](extending-camel.md#_uuid_generator) of the exchanges and messages |
| `VariableRepositoryFactory` | A custom factory of [variable](variables.md) repositories |
| `AwsVaultConfiguration, AzureVaultConfiguration, CyberArkVaultConfiguration, GcpVaultConfiguration, HashicorpVaultConfiguration, IBMSecretsManagerVaultConfiguration, KubernetesConfigMapVaultConfiguration, KubernetesVaultConfiguration, SpringCloudConfigConfiguration, SqlVaultConfiguration` | The access to a [vault](security.md#_configuration_security_using_vaults) |

## Services with Several Beans

 
| Type of the bean | What it does |
| --- | --- |
| `CamelClusterService` | Your [camel-cluster services](clustering.md) |
| `EndpointStrategy` | Your [endpoint strategies](endpoint.md) |
| `EventNotifier` | Your [event notifiers](event-notifier.md) |
| `CamelContextCustomizer` | The customizers, which change the `CamelContext`, in the order of `getOrder()` |
| `DevConsole` | Your [dev consoles](camel-console.md) |
| `HealthCheckRepository` | Your [health check repositories](health-check.md) |
| `InterceptStrategy` | Your intercept strategies |
| `LifecycleStrategy` | Your lifecycle strategies |
| `LogListener` | The log listeners |
| `ModelLifecycleStrategy` | Your model lifecycle strategies |
| `RoutePolicyFactory` | Your [route policy factories](route-policy.md) |
| `ThreadPoolProfile` | The [thread pool profiles](threading-model.md), with at most one default profile |
| `TypeConverters` | Your [type converters](type-converter.md) |

To write such a class, see [Extending Camel](extending-camel.md).