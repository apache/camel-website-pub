# AWS CloudWatch

**Since Camel 3.1**

**Only producer is supported**

The AWS2 Cloudwatch component allows messages to be sent to an [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/) metrics. The implementation of the Amazon API is provided by the [AWS SDK](https://aws.amazon.com/sdkforjava/).

Prerequisites

You must have a valid Amazon Web Services developer account, and be signed up to use Amazon CloudWatch. More information is available at [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/).

## URI Format

aws2-cw://namespace\[?options\]

The metrics will be created if they don’t already exist.

You can append query options to the URI in the following format: `?options=value&option2=value&…​`

## Configuring Options

Camel components are configured on two separate levels:

-   component level
    
-   endpoint level
    

### Configuring Component Options

At the component level, you set general and shared configurations that are, then, inherited by the endpoints. It is the highest configuration level.

For example, a component may have security settings, credentials for authentication, urls for network connection and so forth.

Some components only have a few options, and others may have many. Because components typically have pre-configured defaults that are commonly used, then you may often only need to configure a few options on a component; or none at all.

You can configure components using:

-   the [Component DSL](../../manual/component-dsl.md).
    
-   in a configuration file (`application.properties`, `*.yaml` files, etc).
    
-   directly in the Java code.
    

### Configuring Endpoint Options

You usually spend more time setting up endpoints because they have many options. These options help you customize what you want the endpoint to do. The options are also categorized into whether the endpoint is used as a consumer (_from_), as a producer (_to_), or both.

Configuring endpoints is most often done directly in the endpoint URI as _path_ and _query_ parameters. You can also use the [Endpoint DSL](../../manual/Endpoint-dsl.md) and [DataFormat DSL](../../manual/dataformat-dsl.md) as a _type safe_ way of configuring endpoints and data formats in Java.

A good practice when configuring options is to use [Property Placeholders](../../manual/using-propertyplaceholder.md).

Property placeholders provide a few benefits:

-   They help prevent using hardcoded urls, port numbers, sensitive information, and other settings.
    
-   They allow externalizing the configuration from the code.
    
-   They help the code to become more flexible and reusable.
    

The following two sections list all the options, firstly for the component followed by the endpoint.

## Component Options

The AWS CloudWatch component supports the following options which are listed below.

   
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

## Endpoint Options

The AWS CloudWatch endpoint is configured using URI syntax:

aws2-cw:namespace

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

Required CW component options

You have to provide the amazonCwClient in the Registry, your accessKey and secretKey, or set useDefaultCredentialsProvider, useProfileCredentialsProvider or useSessionCredentials to true, to access the [Amazon’s CloudWatch](https://aws.amazon.com/cloudwatch/).

## Usage

### Static credentials, Default Credential Provider and Profile Credentials Provider

You have the possibility of avoiding the usage of explicit static credentials by specifying the useDefaultCredentialsProvider option and set it to true.

The order of evaluation for Default Credentials Provider is the following:

-   Java system properties - `aws.accessKeyId` and `aws.secretAccessKey`.
    
-   Environment variables - `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.
    
-   Web Identity Token from AWS STS.
    
-   The shared credentials and config files.
    
-   Amazon ECS container credentials - loaded from the Amazon ECS if the environment variable `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` is set.
    
-   Amazon EC2 Instance profile credentials.
    

You have also the possibility of using Profile Credentials Provider, by specifying the useProfileCredentialsProvider option to true and profileCredentialsName to the profile name.

Only one of static, default and profile credentials could be used at the same time.

For more information about this you can look at [AWS credentials documentation](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html)

### Advanced CloudWatchClient configuration

If you need more control over the `CloudWatchClient` instance configuration you can create your own instance and refer to it from the URI:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("aws2-cw://namespace?amazonCwClient=#client");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="aws2-cw://namespace?amazonCwClient=#client"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: aws2-cw://namespace
            parameters:
              amazonCwClient: "#client"
```

The `#client` refers to a `CloudWatchClient` in the Registry.

## Dependencies

Maven users will need to add the following dependency to their pom.xml.

**pom.xml**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-cw</artifactId>
    <version>${camel-version}</version>
</dependency>
```

where `${camel-version`} must be replaced by the actual version of Camel.

## Examples

### Producer Example

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
  .to("aws2-cw://http://camel.apache.org/aws-cw");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="aws2-cw://http://camel.apache.org/aws-cw"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: aws2-cw://http://camel.apache.org/aws-cw
```

and sends something like

_Java-only: setting CloudWatch metric headers programmatically_

```java
exchange.getIn().setHeader(Cw2Constants.METRIC_NAME, "ExchangesCompleted");
exchange.getIn().setHeader(Cw2Constants.METRIC_VALUE, "2.0");
exchange.getIn().setHeader(Cw2Constants.METRIC_UNIT, "Count");
```

### The metric data of putMetricData

The `putMetricData` operation sends the body when it is a `MetricDatum`, or a collection or an array of `MetricDatum` (each element must be a `MetricDatum`, otherwise the exchange fails; an empty collection or array fails the exchange too, as there is no metric to put). For any other body, the metric is built from the headers and the options: `CamelAwsCwMetricName` or the `name` option, `CamelAwsCwMetricValue` or the `value` option (1 by default), `CamelAwsCwMetricUnit` or the `unit` option (`Count` by default), and `CamelAwsCwMetricTimestamp` or the `timestamp` option.

The unit is the name of a `StandardUnit` of the AWS SDK, such as `Count`, `Bytes` or `Kilobytes/Second`, in any case; an unknown unit fails the exchange. The timestamp header is an `Instant` or a `java.util.Date`.

Amazon CloudWatch accepts at most 1000 `MetricDatum` in one `PutMetricData` call. A larger body fails the exchange locally, with a message that gives the size, instead of being rejected by the service after a full round trip; split the body first, for example with the split EIP.

### Operations

 
| Operation | Description |
| --- | --- |
| `putMetricData` | Puts the metric data of the body, or of the headers and options. See [The metric data of putMetricData](#_the_metric_data_of_putmetricdata). |
| `listMetrics` | Lists the metrics, filtered by the `CamelAwsCwMetricNamespace` and `CamelAwsCwMetricName` headers (or the `namespace` and `name` options) and by the `CamelAwsCwMetricDimensions` header. The body is the `ListMetricsResponse`. The producer sets `CamelAwsCwNextToken` and `CamelAwsCwIsTruncated`; send the next token back in `CamelAwsCwNextToken` for the next page. |
| `describeAlarms` | Describes the alarms. The body is the `DescribeAlarmsResponse`. |
| `describeAlarmsForMetric` | Describes the alarms of one metric. The namespace and the metric name are required, from the headers or the options, and the `CamelAwsCwMetricDimensions` header narrows the metric further. The body is the `DescribeAlarmsForMetricResponse`. |

The `CamelAwsCwMetricDimensions` header is a `Map`. Its keys and values are converted to `String`, so a map built with a Simple expression, which often carries numbers or booleans, works; an entry that cannot be converted fails the exchange with a message that names the header.