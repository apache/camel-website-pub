# ![aws cloudwatch sink](_images/kamelets/aws-cloudwatch-sink.svg) AWS CloudWatch Metrics Sink

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Provided by: "Apache Software Foundation"**

**Support Level for this Kamelet is: "Stable"**

Sends one data point of a custom metric to Amazon CloudWatch for each message, with the name, the value and the unit of the metric taken from headers or options.

Use it to record business or technical numbers from an integration, such as orders processed, items in stock or processing time, and to graph them or set alarms on them in CloudWatch.

Input: the data point comes from the headers and options, and the body, such as text or a Map, is not used, unless it is a List, an array or a `MetricDatum`. The `metric-name` header (or `ce-metricname`) is the name of the metric; it is required unless the `metricName` option is set. The optional `metric-value` header (or `ce-metricvalue`) is the value, a number; when it is not set, the value is `metricValue`, or 1. The optional `metric-unit` header (or `ce-metricunit`) is the unit, such as `Count`, `Seconds`, `Bytes` or `Percent`; when it is not set, the unit is `metricUnit`, or `Count`. A header wins over the option. The optional `metric-dimension-name` and `metric-dimension-value` headers (or `ce-metricdimensionname` and `ce-metricdimensionvalue`) add one dimension, such as `Region` and `eu`. The optional `metric-timestamp` header (or `ce-metrictimestamp`) is the time of the data point. A body that is an AWS SDK `MetricDatum`, built in Java code, or a List or an array of them, is sent as it is instead, one data point for each; the metric headers and options are then not used, only `cwNamespace`. A List or an array of anything else, such as a List of text or of Maps, fails the message with an `IllegalArgumentException`: turn it into text first, or split it. An empty List or array fails the message the same way, and puts no data point.

Output: the message is unchanged.

Good to know: a message without a metric name, when `metricName` is not set either, fails, and so does a value that is not a number or a unit that CloudWatch does not know. Set the options to send the same metric for every message, for example `metricName` `OrdersProcessed` to count the messages. The time in `metric-timestamp` must be a Java `Instant` or `Date`: text is ignored, and then the data point gets the time it is sent. To reach AWS through an HTTP proxy, set `proxyHost` and `proxyPort`, and set `proxyProtocol` to `HTTP` for a proxy that takes plain HTTP, such as Squid. Headers that start with `CamelAwsCw` are removed from the message first, so they cannot change what the Kamelet does.

## Configuration Options

The following table summarizes the configuration options available for the `aws-cloudwatch-sink` Kamelet:

     
| Property | Name | Description | Type | Default | Example |
| --- | --- | --- | --- | --- | --- |
| **cwNamespace** | CloudWatch Namespace | **Required** The namespace that groups your metrics in CloudWatch, such as `MyApp/Orders`. It must not start with `AWS/`, which is kept for the metrics of AWS services. | string |  | MyApp/Orders |
| **region** | AWS Region | **Required** The AWS region of the metrics, as a region code such as `eu-west-1` or `us-east-1`. Enum values: \* ap-south-1 \* eu-south-1 \* us-gov-east-1 \* me-central-1 \* ca-central-1 \* eu-central-1 \* us-iso-west-1 \* us-west-1 \* us-west-2 \* af-south-1 \* eu-north-1 \* eu-west-3 \* eu-west-2 \* eu-west-1 \* ap-northeast-3 \* ap-northeast-2 \* ap-northeast-1 \* me-south-1 \* sa-east-1 \* ap-east-1 \* cn-north-1 \* us-gov-west-1 \* ap-southeast-1 \* ap-southeast-2 \* us-iso-east-1 \* ap-southeast-3 \* us-east-1 \* us-east-2 \* cn-northwest-1 \* us-isob-east-1 \* aws-global \* aws-cn-global \* aws-us-gov-global \* aws-iso-global \* aws-iso-b-global | string |  | eu-west-1 |
| **accessKey** | Access Key | The access key ID of an IAM user, which you create in the AWS console under IAM, Users, Security credentials. Use it together with `secretKey`. Leave both out when `useDefaultCredentialsProvider` or `useProfileCredentialsProvider` is true. | string |  |  |
| **metricName** | Metric Name | The name of the metric, such as `OrdersProcessed`, for the messages without a `metric-name` header. Up to 255 characters, which can be letters, digits, spaces and punctuation. When neither is set, the message fails. | string |  | OrdersProcessed |
| **metricUnit** | Metric Unit | The unit of the value, for the messages without a `metric-unit` header. When neither is set, the unit is `Count`. Enum values: \* Seconds \* Microseconds \* Milliseconds \* Bytes \* Kilobytes \* Megabytes \* Gigabytes \* Terabytes \* Bits \* Kilobits \* Megabits \* Gigabits \* Terabits \* Percent \* Count \* Bytes/Second \* Kilobytes/Second \* Megabytes/Second \* Gigabytes/Second \* Terabytes/Second \* Bits/Second \* Kilobits/Second \* Megabits/Second \* Gigabits/Second \* Terabits/Second \* Count/Second \* None | string |  | Milliseconds |
| **metricValue** | Metric Value | The value of the data point, a number, for the messages without a `metric-value` header. When neither is set, the value is 1. | number |  | 1 |
| **overrideEndpoint** | Endpoint Overwrite | If true, it connects to the address in `uriEndpointOverride` instead of to AWS. Use it for a local stand-in of AWS such as LocalStack. | boolean | false |  |
| **profileCredentialsName** | Profile Credentials Name | The name of the profile in the AWS credentials file. Only used when `useProfileCredentialsProvider` is true; when it is not set, the default profile is used. | string |  | production |
| **proxyHost** | Proxy Host | The host name or IP address of an HTTP proxy to send the calls to AWS through, such as the proxy of a company network. Used only together with `proxyPort`. When it is not set, the calls go straight to AWS. | string |  | proxy.example.com |
| **proxyPort** | Proxy Port | The port of the proxy in `proxyHost`, such as `3128` for Squid. Used only together with `proxyHost`. | integer |  | 3128 |
| **proxyProtocol** | Proxy Protocol | How to talk to the proxy itself: `HTTP` or `HTTPS`. It is not the protocol of the calls to AWS, which stay encrypted, as the proxy only passes them on. When it is not set, it is `HTTPS`, which needs a proxy that takes TLS connections. Most company proxies, such as Squid, take plain HTTP: set `HTTP` for them. With the wrong one, every call fails, for example with `Unsupported or unrecognized SSL message`. Enum values: \* HTTP \* HTTPS | string |  | HTTP |
| **secretKey** | Secret Key | The secret access key that belongs to `accessKey`. The AWS console shows it only once, when the access key is created. | string |  |  |
| **sessionToken** | Session Token | The session token of temporary credentials, which comes with their access key and secret key, for example from AWS STS when you assume an IAM role. Only used when `useSessionCredentials` is true. | string |  |  |
| **uriEndpointOverride** | Overwrite Endpoint URI | The address to connect to instead of AWS, as a URL such as `[http://localhost:4566](http://localhost:4566)` for LocalStack. Only used when `overrideEndpoint` is true. | string |  | http://localhost:4566 |
| **useDefaultCredentialsProvider** | Default Credentials Provider | If true, the credentials are found in the environment instead of in `accessKey` and `secretKey`: the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` environment variables, the `~/.aws/credentials` file, or the IAM role of the EC2 instance, ECS task or Kubernetes pod the integration runs on. | boolean | false |  |
| **useProfileCredentialsProvider** | Profile Credentials Provider | If true, the credentials are read from a named profile in the AWS credentials file (`~/.aws/credentials`), as the AWS CLI does. Name the profile in `profileCredentialsName`. | boolean | false |  |
| **useSessionCredentials** | Session Credentials | If true, it logs in with temporary credentials: `accessKey`, `secretKey` and `sessionToken`, such as the ones AWS STS gives when you assume an IAM role. | boolean | false |  |

## Dependencies

At runtime, the `aws-cloudwatch-sink` Kamelet relies upon the presence of the following dependencies:

-   camel:aws2-cw
    
-   camel:kamelet
    

## Camel JBang usage

### **Prerequisites**

-   You’ve installed [JBang](https://www.jbang.dev/).
    
-   You have executed the following command:
    

```shell
jbang app install camel@apache/camel
```

Supposing you have a file named route.yaml with this content:

```yaml
- route:
    from:
      uri: "kamelet:timer-source"
      parameters:
        period: 10000
        message: 'test'
      steps:
        - to:
            uri: "kamelet:aws-cloudwatch-sink"
```

You can now run it directly through the following command

```shell
camel run route.yaml
```

## AWS Cloudwatch Sink Kamelet Description

### Authentication methods

In this Kamelet you can avoid using explicit static credentials by specifying the `useDefaultCredentialsProvider` option and set it to `true`.

The order of evaluation for Default Credentials Provider is the following:

-   Java system properties - `aws.accessKeyId` and `aws.secretKey`.
    
-   Environment variables - `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.
    
-   Web Identity Token from AWS STS.
    
-   The shared credentials and config files.
    
-   Amazon ECS container credentials - loaded from the Amazon ECS if the environment variable `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` is set.
    
-   Amazon EC2 Instance profile credentials.
    

You can also use the Profile Credentials Provider, by setting the `useProfileCredentialsProvider` option to `true` and `profileCredentialsName` to the profile name.

Only one of access key/secret key or default credentials provider could be used

For more information, see the [AWS credentials documentation](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html)

### Metric Headers

In this Kamelet you could use the following headers for metrics:

-   `metric-name` / `ce-metricname` for the metric name.
    
-   `metric-value` / `ce-metricvalue` for the metric value.
    
-   `metric-unit` / `ce-metricunit` for the metric unit.
    
-   `metric-timestamp` / `ce-metrictimestamp` for the metric timestamp.
    
-   `metric-dimension-name` / `ce-metricdimensionname` for the dimension name.
    
-   `metric-dimension-value` / `ce-metricdimensionvalue` for the dimension value.
    

### The Same Metric for Every Message

To send the same metric for every message, set `metricName`, and `metricValue` and `metricUnit` if needed, instead of the headers. A header wins over the option, so a message can still send another metric. Without a value, the value is 1, and without a unit, the unit is `Count`: with only `metricName`, the metric counts the messages.

The step that sends to the Kamelet, in a route:

```yaml
- to:
    uri: "kamelet:aws-cloudwatch-sink"
    parameters:
      cwNamespace: "MyApp/Orders"
      region: "eu-west-1"
      useDefaultCredentialsProvider: true
      metricName: "OrdersProcessed"
```

### Through an HTTP Proxy

Where AWS can be reached only through an HTTP proxy, as in many company networks, set `proxyHost` and `proxyPort` to the proxy. `proxyProtocol` is how the Kamelet talks to the proxy itself, not to AWS: it is `HTTPS` when it is not set, so set it to `HTTP` for a proxy that takes plain HTTP, such as Squid. The calls to AWS stay encrypted, as the proxy only passes them on. The Kamelet has no option for a proxy user or password.

The step that sends to the Kamelet, in a route:

```yaml
- to:
    uri: "kamelet:aws-cloudwatch-sink"
    parameters:
      cwNamespace: "MyApp/Orders"
      region: "eu-west-1"
      useDefaultCredentialsProvider: true
      proxyHost: "proxy.example.com"
      proxyPort: 3128
      proxyProtocol: "HTTP"
```

## Kamelet source file

[https://github.com/apache/camel-kamelets/blob/main/kamelets/aws-cloudwatch-sink.kamelet.yaml](https://github.com/apache/camel-kamelets/blob/main/kamelets/aws-cloudwatch-sink.kamelet.yaml)