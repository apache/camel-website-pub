# Keda Trait

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The KEDA trait allows you to configure KEDA autoscalers to scale up and down based of events.

This trait is available in the following profiles: **Kubernetes, Knative, OpenShift**.

## Configuration

Trait properties can be specified when running any integration with the CLI:

```console
$ kamel run --trait keda.[key]=[value] --trait keda.[key2]=[value2] integration.yaml
```

The following configuration options are available:

  
| Property | Type | Description |
| --- | --- | --- |
| `keda.enabled` | `bool` | Can be used to enable or disable a trait. All traits share this common property. |
| `keda.pollingInterval` | `int32` | Interval (seconds) to check each trigger on. |
| `keda.cooldownPeriod` | `int32` | The wait period between the last active trigger reported and scaling the resource back to 0. |
| `keda.idleReplicaCount` | `int32` | Enabling this property allows KEDA to scale the resource down to the specified number of replicas. |
| `keda.minReplicaCount` | `int32` | Minimum number of replicas. |
| `keda.maxReplicaCount` | `int32` | Maximum number of replicas. |
| `keda.triggers` | `[]github.com/apache/camel-k/v2/pkg/apis/camel/v1/trait.KedaTrigger` | Definition of triggers according to the KEDA format. Each trigger must contain `type` field corresponding to the name of a KEDA autoscaler and a key/value map named `metadata` containing specific trigger options and optionally a mapping of secrets, used by Keda operator to poll resources according to the autoscaler type. |
| `keda.auto` | `bool` | Automatically discover KEDA triggers from Camel component URIs. |
| `keda.autoMetadata` | `map[string]map[string]string` | Additional metadata to merge into auto-discovered triggers. Keys are trigger types (e.g., "kafka"), values are maps of metadata key-value pairs to merge (e.g., {"lagThreshold": "10"}). |
> **Note**
> the variable names are "snake case" if you’re using in `kamel` CLI, for example `trait.myParam` has to be translated as `-t trait.my-param`

## Automatic scaler discovery

When `keda.auto` is enabled, Camel K inspects the consumer endpoints in an Integration and creates KEDA triggers for components with a registered scaler mapping. A scaler is the KEDA adapter that reads metrics from an external system and uses them to determine when a workload should scale. See the [KEDA scaler concepts](https://keda.sh/docs/latest/concepts/scaling-deployments/) documentation for more information.

Automatic discovery currently supports the following Camel components:

-   `activemq`: creates an Apache ActiveMQ trigger from destination and broker values in the endpoint URI. See the [KEDA Apache ActiveMQ scaler](https://keda.sh/docs/latest/scalers/activemq/) documentation for the available trigger metadata.
    
-   `kafka`: creates an Apache Kafka trigger from the topic, broker, and consumer-group values in the endpoint URI. See the [KEDA Apache Kafka scaler](https://keda.sh/docs/latest/scalers/apache-kafka/) documentation for the available trigger metadata.
    
-   `aws2-sqs`: creates an AWS SQS Queue trigger. `queueURL` comes from the `queueUrl` endpoint parameter, or is built from a queue ARN, or from the queue name with the `region` and `queueOwnerAWSAccountId` parameters. Otherwise the plain queue name is used, which KEDA accepts when it is unambiguous. `awsRegion` comes from `region` or the ARN, and `awsEndpoint` from `uriEndpointOverride` when `overrideEndpoint=true`. Set other metadata, such as `queueLength`, with `keda.autoMetadata`, and credentials with a KEDA `TriggerAuthentication`. See the [KEDA AWS SQS Queue scaler](https://keda.sh/docs/latest/scalers/aws-sqs/) documentation for the available trigger metadata.
    
-   `pulsar`: creates an Apache Pulsar trigger from the topic in the endpoint URI and the `subscriptionName` option (Camel’s default `subs` when it is not set). When the service URL (`serviceUrl` option or `camel.component.pulsar.service-url` property) uses the `pulsar://` scheme, `adminURL` is set to `[http://<host>:8080](http://\<host\>:8080)`; for TLS or a custom admin port, set it with `keda.autoMetadata`. See the [KEDA Apache Pulsar scaler](https://keda.sh/docs/latest/scalers/pulsar/) documentation for the available trigger metadata.
    
-   `spring-rabbitmq`: creates a RabbitMQ trigger whose `queueName` is the `queues` value of the endpoint URI, when it names a single queue. The broker address is not part of the URI: a `host` endpoint parameter, when present, is used as the trigger `host` as is; otherwise set `host`, together with `mode` and `value`, with `keda.autoMetadata`. See the [KEDA RabbitMQ Queue scaler](https://keda.sh/docs/latest/scalers/rabbitmq-queue/) documentation for the available trigger metadata.
    
-   `azure-servicebus`: creates an Azure Service Bus trigger from the queue or topic name in the endpoint URI. `serviceBusType=topic` maps the path to `topicName` and requires `subscriptionName`; otherwise the path maps to `queueName`. The `serviceBusType`, `subscriptionName`, and `fullyQualifiedNamespace` options fall back to the corresponding `camel.component.azure-servicebus.*` properties. A public-cloud fully qualified namespace is reduced to the KEDA `namespace` metadata. For other Azure clouds, configure `namespace`, `cloud`, and `endpointSuffix` with `keda.autoMetadata`. The connection string is never copied from the endpoint URI into trigger metadata. For environment-based authentication, set `connectionFromEnv` with `keda.autoMetadata` and expose that variable through the environment trait (`traits.environment.vars`), using a Secret reference for the connection string (for example, `SERVICEBUS_CONNECTION=secret:my-secret/connection`). Alternatively, configure authentication with `keda.triggers` and a `TriggerAuthentication`. See the [KEDA Azure Service Bus scaler](https://keda.sh/docs/latest/scalers/azure-service-bus/) documentation for the available trigger metadata.
    
-   `nats`: creates a NATS JetStream trigger for a JetStream consumer with a durable name (`jetstreamEnabled=true`, `jetstreamName` and `durableName`, as endpoint options or `camel.component.nats.*` properties). The stream is `jetstreamName`, the consumer is `<durableName>-durable` (the name Camel gives the durable consumer) and the account is `$G`, the default account of a NATS server without configured accounts. When `servers` is set, `natsServerMonitoringEndpoint` is set to `<host>:8222` of the first server. The Camel consumer creates the stream and the durable consumer when it first runs, so it has to run once before it can scale from zero. Core NATS subjects and ephemeral JetStream consumers produce no trigger. A custom `consumerConfiguration`, another account or monitoring endpoint can be set with `keda.autoMetadata`. See the [KEDA NATS JetStream scaler](https://keda.sh/docs/latest/scalers/nats-jetstream/) documentation for the available trigger metadata.
    
-   `jms` with an explicit IBM MQ selection: creates an IBM MQ trigger for queue destinations only when `keda.autoMetadata` contains an `ibmmq` entry and the required IBM MQ Admin REST `host` is supplied. This is an explicit opt-in, not provider detection; use it only when the configured JMS `ConnectionFactory` connects to IBM MQ. A generic JMS endpoint without this opt-in does not create an IBM MQ trigger, and topic or temporary destinations are not mapped. See the [KEDA IBM MQ scaler](https://keda.sh/docs/latest/scalers/ibm-mq/) documentation for the required metadata and authentication options.
    

Unsupported Camel components do not produce an automatically discovered trigger. You can still configure their KEDA triggers explicitly with `keda.triggers`.