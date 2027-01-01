# AWS CloudWatch

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send metrics to Amazon CloudWatch, such as the number of orders, and ask for metrics and alarms.

> **Tip**
> For metrics about your routes, such as how many messages they have processed, use [Micrometer](micrometer-component.md), which can also send to CloudWatch.

-   **Category**: Cloud, Monitoring
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-cw.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-cw.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws cloud-watch` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-cw</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-cw-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-cw</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-cw` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (25) | [Message Headers](#_generated_headers) (14) | [Message Body](#_generated_body)

## Example

This route sends the total of each order as a metric:

**Java**

```java
from("direct:order")
    .setHeader("CamelAwsCwMetricValue", simple("${header.total}"))
    .to("aws2-cw:Shop?name=OrderTotal&unit=None");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <setHeader name="CamelAwsCwMetricValue">
    <simple>${header.total}</simple>
  </setHeader>
  <to uri="aws2-cw:Shop?name=OrderTotal&amp;unit=None"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - setHeader:
            name: CamelAwsCwMetricValue
            expression:
              simple:
                expression: "${header.total}"
        - to:
            uri: aws2-cw:Shop
            parameters:
              name: OrderTotal
              unit: None
```

`Shop` is the namespace, which is a name of your choice to keep your metrics together. Without a value, Camel sends `1`, so this is all you need to count something: `aws2-cw:Shop?name=OrdersReceived`.

> **Important**
> AWS charges for each metric and each call. When you have many messages, collect the values first, see [Many Values in One Call](#_many_values_in_one_call).

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-cw.use-default-credentials-provider = true
camel.component.aws2-cw.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right `cloudwatch:PutMetricData`.

## Describe a Metric

You can set each part as an option of the endpoint, or for one message as a header:

  
| Header | Option | What it is |
| --- | --- | --- |
| `CamelAwsCwMetricName` | `name` | The name. Required |
| `CamelAwsCwMetricValue` | `value` | The value: `1` by default |
| `CamelAwsCwMetricUnit` | `unit` | Such as `Count`, `Bytes` or `Seconds`, and `Count` by default. An unknown unit fails |
| `CamelAwsCwMetricTimestamp` | `timestamp` | The time. In the header, it is an `Instant` or a `Date`. By default, it is now |
| `CamelAwsCwMetricDimensions` |  | A `Map` to tell values apart, such as with `shop` and `Hamburg`. Each combination is a metric of its own, which you pay |
| `CamelAwsCwMetricNamespace` | The name after the colon | The namespace |

### Many Values in One Call

When the body is a `MetricDatum` of the AWS library, or a list of them, Camel sends them in one call. This route sends the totals of one minute:

_Java-only: the metrics are objects of the AWS library_

```java
from("direct:orders")
    .setBody(e -> MetricDatum.builder().metricName("OrderTotal")
        .value(e.getMessage().getHeader("total", Double.class))
        .timestamp(Instant.now()).build())
    .aggregate(constant(true), new GroupedBodyAggregationStrategy())
        .completionInterval(60000).completionSize(1000)
        .to("aws2-cw:Shop")
    .end();
```

AWS takes up to 1,000 values in one call. A longer list fails.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsCwOperation`. Without it, the operation is `putMetricData`. The names of all headers start with `CamelAwsCw`, which is left out here.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| `putMetricData` | Sends metrics | `MetricName`, `MetricValue`, `MetricUnit`, `MetricTimestamp`, `MetricDimensions`, `MetricNamespace` |
| `listMetrics` | Lists the metrics of the namespace | `MetricNamespace`, `MetricName`, `MetricDimensions`, `NextToken` |
| `describeAlarms` | Lists the alarms, such as all with the state `ALARM` | `AlarmName`, `AlarmState`, `MaxResults`, `NextToken` |
| `describeAlarmsForMetric` | Lists the alarms of one metric | `MetricNamespace`, `MetricName`, `MetricDimensions` |

A list comes in pages. When the header `CamelAwsCwIsTruncated` is `true`, call it again, with the header `CamelAwsCwNextToken` that the last call has set.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws cloud-watch --background
```

Tell Camel to use it:

```properties
camel.component.aws2-cw.access-key = accesskey
camel.component.aws2-cw.secret-key = secretkey
camel.component.aws2-cw.region = us-east-1
camel.component.aws2-cw.override-endpoint = true
camel.component.aws2-cw.uri-endpoint-override = http://localhost:4566
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS CloudWatch endpoint is configured using URI syntax:

```
aws2-cw:namespace
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **namespace** (producer) | **Required** The CloudWatch namespace of the metrics, for example MyApp/Orders. putMetricData puts the metric data into it, listMetrics lists only the metrics of it, and describeAlarmsForMetric looks up the metric in it. The CamelAwsCwMetricNamespace header replaces it. putMetricData fails for a namespace that starts with AWS/, which CloudWatch reserves for the metrics of AWS services. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (producer) | The metric name. putMetricData uses it for the metric that it builds when the body is not a MetricDatum, listMetrics lists only the metrics with this name, and describeAlarmsForMetric, which requires a metric name, describes the alarms of this metric. The CamelAwsCwMetricName header replaces it. |  | String |
| **operation** (producer) | 
The operation that the producer performs: putMetricData puts metric data, listMetrics lists metrics, describeAlarms describes alarms, and describeAlarmsForMetric describes the alarms of one metric. The CamelAwsCwOperation header replaces this option.

Enum values:

-   putMetricData
    
-   listMetrics
    
-   describeAlarms
    
-   describeAlarmsForMetric
    





 | putMetricData | Cw2Operations |
| **overrideEndpoint** (producer) | Whether the CloudWatch client sends the requests to the URI of the uriEndpointOverride option instead of the CloudWatch endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **region** (producer) | 

The ID of the AWS region of CloudWatch, in lower case, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). If not set, the AWS SDK resolves the region itself, for example from the AWS\_REGION environment variable.

Enum values:

-   ap-south-2
    
-   ap-south-1
    
-   eu-south-1
    
-   eu-south-2
    
-   us-gov-east-1
    
-   me-central-1
    
-   il-central-1
    
-   ca-central-1
    
-   eu-central-1
    
-   us-iso-west-1
    
-   eu-central-2
    
-   eu-isoe-west-1
    
-   us-west-1
    
-   us-west-2
    
-   af-south-1
    
-   eu-north-1
    
-   eu-west-3
    
-   eu-west-2
    
-   eu-west-1
    
-   ap-northeast-3
    
-   ap-northeast-2
    
-   ap-northeast-1
    
-   me-south-1
    
-   sa-east-1
    
-   ap-east-1
    
-   cn-north-1
    
-   ca-west-1
    
-   us-gov-west-1
    
-   ap-southeast-1
    
-   ap-southeast-2
    
-   us-iso-east-1
    
-   ap-southeast-3
    
-   ap-southeast-4
    
-   us-east-1
    
-   us-east-2
    
-   cn-northwest-1
    
-   us-isob-east-1
    
-   aws-global
    
-   aws-cn-global
    
-   aws-us-gov-global
    
-   aws-iso-global
    
-   aws-iso-b-global
    





 |  | String |
| **timestamp** (producer) | The timestamp of the metric that putMetricData builds when the body is not a MetricDatum, as an ISO-8601 instant such as 2026-11-18T22:00:00Z. The CamelAwsCwMetricTimestamp header replaces it. If neither is set, CloudWatch uses the time it receives the data. CloudWatch accepts timestamps from up to two weeks in the past to up to two hours in the future. |  | Instant |
| **unit** (producer) | The unit of the metric that putMetricData builds when the body is not a MetricDatum: the name of a StandardUnit of CloudWatch, such as Count, Bytes, Percent or Kilobytes/Second, or its constant name, such as KILOBYTES\_SECOND, in any case. An unknown unit fails the exchange. The CamelAwsCwMetricUnit header replaces it, and the unit is Count when neither is set. |  | String |
| **uriEndpointOverride** (producer) | The URI that the CloudWatch client sends the requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **value** (producer) | The value of the metric that putMetricData builds when the body is not a MetricDatum. The CamelAwsCwMetricValue header replaces it, and the value is 1 when neither is set. CloudWatch rejects NaN, infinity, and values outside the range -2360 to 2360. |  | Double |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **amazonCwClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.cloudwatch.CloudWatchClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | CloudWatchClient |
| **proxyHost** (proxy) | The host name of the proxy that the CloudWatch client uses. The client uses a proxy only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the CloudWatch client uses. The client uses a proxy only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy that the CloudWatch client uses. It is used only when the proxyHost and proxyPort options are both set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonCwClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonCwClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the CloudWatch client accepts any TLS certificate of the server without checking it. It applies whether or not the endpoint is overridden. Use it only for tests, for example with a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-cw.`

All 25 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of this component start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. |  | Cw2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **name** (producer) | The metric name. putMetricData uses it for the metric that it builds when the body is not a MetricDatum, listMetrics lists only the metrics with this name, and describeAlarmsForMetric, which requires a metric name, describes the alarms of this metric. The CamelAwsCwMetricName header replaces it. |  | String |
| **operation** (producer) | 
The operation that the producer performs: putMetricData puts metric data, listMetrics lists metrics, describeAlarms describes alarms, and describeAlarmsForMetric describes the alarms of one metric. The CamelAwsCwOperation header replaces this option.

Enum values:

-   putMetricData
    
-   listMetrics
    
-   describeAlarms
    
-   describeAlarmsForMetric
    





 | putMetricData | Cw2Operations |
| **overrideEndpoint** (producer) | Whether the CloudWatch client sends the requests to the URI of the uriEndpointOverride option instead of the CloudWatch endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **region** (producer) | 

The ID of the AWS region of CloudWatch, in lower case, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). If not set, the AWS SDK resolves the region itself, for example from the AWS\_REGION environment variable.

Enum values:

-   ap-south-2
    
-   ap-south-1
    
-   eu-south-1
    
-   eu-south-2
    
-   us-gov-east-1
    
-   me-central-1
    
-   il-central-1
    
-   ca-central-1
    
-   eu-central-1
    
-   us-iso-west-1
    
-   eu-central-2
    
-   eu-isoe-west-1
    
-   us-west-1
    
-   us-west-2
    
-   af-south-1
    
-   eu-north-1
    
-   eu-west-3
    
-   eu-west-2
    
-   eu-west-1
    
-   ap-northeast-3
    
-   ap-northeast-2
    
-   ap-northeast-1
    
-   me-south-1
    
-   sa-east-1
    
-   ap-east-1
    
-   cn-north-1
    
-   ca-west-1
    
-   us-gov-west-1
    
-   ap-southeast-1
    
-   ap-southeast-2
    
-   us-iso-east-1
    
-   ap-southeast-3
    
-   ap-southeast-4
    
-   us-east-1
    
-   us-east-2
    
-   cn-northwest-1
    
-   us-isob-east-1
    
-   aws-global
    
-   aws-cn-global
    
-   aws-us-gov-global
    
-   aws-iso-global
    
-   aws-iso-b-global
    





 |  | String |
| **timestamp** (producer) | The timestamp of the metric that putMetricData builds when the body is not a MetricDatum, as an ISO-8601 instant such as 2026-11-18T22:00:00Z. The CamelAwsCwMetricTimestamp header replaces it. If neither is set, CloudWatch uses the time it receives the data. CloudWatch accepts timestamps from up to two weeks in the past to up to two hours in the future. |  | Instant |
| **unit** (producer) | The unit of the metric that putMetricData builds when the body is not a MetricDatum: the name of a StandardUnit of CloudWatch, such as Count, Bytes, Percent or Kilobytes/Second, or its constant name, such as KILOBYTES\_SECOND, in any case. An unknown unit fails the exchange. The CamelAwsCwMetricUnit header replaces it, and the unit is Count when neither is set. |  | String |
| **uriEndpointOverride** (producer) | The URI that the CloudWatch client sends the requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **value** (producer) | The value of the metric that putMetricData builds when the body is not a MetricDatum. The CamelAwsCwMetricValue header replaces it, and the value is 1 when neither is set. CloudWatch rejects NaN, infinity, and values outside the range -2360 to 2360. |  | Double |
| **amazonCwClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.cloudwatch.CloudWatchClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | CloudWatchClient |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the CloudWatch client uses. The client uses a proxy only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the CloudWatch client uses. The client uses a proxy only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy that the CloudWatch client uses. It is used only when the proxyHost and proxyPort options are both set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonCwClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonCwClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the CloudWatch client accepts any TLS certificate of the server without checking it. It applies whether or not the endpoint is overridden. Use it only for tests, for example with a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS CloudWatch component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsCwOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-cw/latest/org/apache/camel/component/aws2/cw/Cw2Constants.html#OPERATION) | 
The operation that the producer performs, which replaces the operation option: putMetricData, listMetrics, describeAlarms or describeAlarmsForMetric.

Enum values:

-   putMetricData
    
-   listMetrics
    
-   describeAlarms
    
-   describeAlarmsForMetric
    





 |  | Cw2Operations |
| **CamelAwsCwMetricNamespace** (producer) Constant: [`METRIC_NAMESPACE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-cw/latest/org/apache/camel/component/aws2/cw/Cw2Constants.html#METRIC_NAMESPACE) | The CloudWatch namespace of the metric, which replaces the namespace of the endpoint for putMetricData, listMetrics and describeAlarmsForMetric. |  | String |
| **CamelAwsCwMetricName** (producer) Constant: [`METRIC_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-cw/latest/org/apache/camel/component/aws2/cw/Cw2Constants.html#METRIC_NAME) | The metric name, which replaces the name option: the name of the metric that putMetricData builds when the body is not a MetricDatum, the name that listMetrics lists the metrics of, and the metric that describeAlarmsForMetric describes the alarms of. |  | String |
| **CamelAwsCwMetricValue** (producer) Constant: [`METRIC_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-cw/latest/org/apache/camel/component/aws2/cw/Cw2Constants.html#METRIC_VALUE) | The value of the metric that putMetricData builds when the body is not a MetricDatum, which replaces the value option. The value is 1 when neither is set. |  | Double |
| **CamelAwsCwMetricUnit** (producer) Constant: [`METRIC_UNIT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-cw/latest/org/apache/camel/component/aws2/cw/Cw2Constants.html#METRIC_UNIT) | The unit of the metric that putMetricData builds when the body is not a MetricDatum, which replaces the unit option: the name of a StandardUnit, such as Count, Bytes or Kilobytes/Second, or its constant name, in any case. The unit is Count when neither is set. |  | String |
| **CamelAwsCwMetricTimestamp** (producer) Constant: [`METRIC_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-aws2-cw/latest/org/apache/camel/component/aws2/cw/Cw2Constants.html#METRIC_TIMESTAMP) | The timestamp of the metric that putMetricData builds when the body is not a MetricDatum, an Instant or a java.util.Date, which replaces the timestamp option. If neither is set, CloudWatch uses the time it receives the data. |  | Instant |
| **CamelAwsCwMetricDimensions** (producer) Constant: [`METRIC_DIMENSIONS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-cw/latest/org/apache/camel/component/aws2/cw/Cw2Constants.html#METRIC_DIMENSIONS) | The dimensions, as a map of dimension names to dimension values. putMetricData adds them to the metric that it builds when the body is not a MetricDatum, unless the CamelAwsCwMetricDimensionName and CamelAwsCwMetricDimensionValue headers are both set. listMetrics lists only the metrics with these dimensions, where a null value matches any value of the dimension, and describeAlarmsForMetric describes the alarms of the metric with these dimensions. |  | Map |
| **CamelAwsCwMetricDimensionName** (producer) Constant: [`METRIC_DIMENSION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-cw/latest/org/apache/camel/component/aws2/cw/Cw2Constants.html#METRIC_DIMENSION_NAME) | The name of a single dimension that putMetricData adds to the metric that it builds when the body is not a MetricDatum. It is used only together with the CamelAwsCwMetricDimensionValue header, and the CamelAwsCwMetricDimensions header is then not used. The other operations do not use it. |  | String |
| **CamelAwsCwMetricDimensionValue** (producer) Constant: [`METRIC_DIMENSION_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-cw/latest/org/apache/camel/component/aws2/cw/Cw2Constants.html#METRIC_DIMENSION_VALUE) | The value of the single dimension of the CamelAwsCwMetricDimensionName header, which putMetricData adds to the metric that it builds when the body is not a MetricDatum. The other operations do not use it. |  | String |
| **CamelAwsCwAlarmName** (producer) Constant: [`ALARM_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-cw/latest/org/apache/camel/component/aws2/cw/Cw2Constants.html#ALARM_NAME) | The name of the alarm that describeAlarms describes. If not set, describeAlarms describes all the metric alarms, or those in the state of the CamelAwsCwAlarmState header. |  | String |
| **CamelAwsCwAlarmState** (producer) Constant: [`ALARM_STATE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-cw/latest/org/apache/camel/component/aws2/cw/Cw2Constants.html#ALARM_STATE) | The state of the alarms that describeAlarms describes: OK, ALARM or INSUFFICIENT\_DATA. |  | String |
| **CamelAwsCwNextToken** (producer) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-cw/latest/org/apache/camel/component/aws2/cw/Cw2Constants.html#NEXT_TOKEN) | The token of the next page of results of listMetrics and describeAlarms. On the request, the token that the previous call returned, to get the next page. After the call, the producer sets it to the token of the response, which is null on the last page. |  | String |
| **CamelAwsCwMaxResults** (producer) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-cw/latest/org/apache/camel/component/aws2/cw/Cw2Constants.html#MAX_RESULTS) | The maximum number of alarms that describeAlarms returns in one page, from 1 to 100. listMetrics does not use it. |  | Integer |
| **CamelAwsCwIsTruncated** (producer) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-cw/latest/org/apache/camel/component/aws2/cw/Cw2Constants.html#IS_TRUNCATED) | Set by listMetrics and describeAlarms: true when the response has a next token, so more results can be fetched with the CamelAwsCwNextToken header. |  | Boolean |

## Message Body

The message body at each side of the AWS CloudWatch component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | putMetricData sends a body that is a MetricDatum of the AWS SDK or a collection or an array of them, and an empty one or one with another element fails; with another body the metric comes from the CamelAwsCwMetric\* headers or the name, value and unit options. The other operations do not use the body. |
| **Producer output** | `unchanged` | 
Unchanged after putMetricData, the default. The response of the AWS SDK for listMetrics, describeAlarms and describeAlarmsForMetric.

-   With `operation=listMetrics`: `pojo` (`software.amazon.awssdk.services.cloudwatch.model.ListMetricsResponse`)
    
-   With `operation=describeAlarms`: `pojo` (`software.amazon.awssdk.services.cloudwatch.model.DescribeAlarmsResponse`)
    
-   With `operation=describeAlarmsForMetric`: `pojo` (`software.amazon.awssdk.services.cloudwatch.model.DescribeAlarmsForMetricResponse`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).