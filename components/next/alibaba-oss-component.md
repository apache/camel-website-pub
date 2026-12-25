# Alibaba Object Storage Service (OSS)

**Since Camel 4.23**

**Both producer and consumer are supported**

The Alibaba Cloud Object Storage Service (OSS) component allows you to integrate with [Alibaba Cloud OSS](https://www.alibabacloud.com/product/object-storage-service).

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-alibaba-oss</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI Format

alibaba-oss:bucketName\[?options\]

The `operation` query parameter selects the OSS operation to perform (for example `putObject`, `getObject`, `listObjects`).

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

The Alibaba Object Storage Service (OSS) component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Endpoint Options

The Alibaba Object Storage Service (OSS) endpoint is configured using URI syntax:

alibaba-oss:bucketName

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bucketName** (common) | The name of the bucket, or of the destination bucket for copyObject. The CamelAlibabaOssBucketName exchange property replaces this option for the producer, and a header of the same name replaces both. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **endpoint** (common) | The endpoint of Object Storage Service, for example oss-cn-hangzhou.aliyuncs.com. If not set, the SDK builds it from the region option. The region option is needed as well. |  | String |
| **includeBody** (common) | If true, the content of an object is read into a byte array, which is the body. If false, the body is the stream of the content of the object, which is closed when the exchange is done. The option holds for each consumed object and for the getObject operation. For large objects, also disable stream caching for the route, or let stream caching spool to disk, so that an object is not read into memory. | true | boolean |
| **prefix** (common) | The prefix of the names of the objects to list, for the consumer and for listObjects. The CamelAlibabaOssPrefix exchange property replaces this option for the producer, and a header of the same name replaces both. |  | String |
| **region** (common) | The region ID of the bucket, for example cn-hangzhou. The SDK uses it to sign requests, and to build the endpoint when the endpoint option is not set. The Camel endpoint needs it to create its client, also when the endpoint option is set. |  | String |
| **deleteAfterRead** (consumer) | Whether to delete the object from the bucket after it is processed successfully. If false, the consumer consumes the object again in a later poll. | false | boolean |
| **maxMessagesPerPoll** (consumer) | The maximum number of objects that the consumer lists in one poll. Object Storage Service accepts a value of at most 1000. The consumer treats a value of 0 or less as 10. | 10 | int |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **maxKeys** (producer) | The maximum number of objects that the producer returns for listObjects, or all of them if no value is set. The producer asks for at most 999 objects per request. The CamelAlibabaOssMaxKeys exchange property replaces this option, and a header of the same name replaces both. |  | Integer |
| **objectName** (producer) | The name of the object for the producer, or of the destination object for copyObject. The CamelAlibabaOssObjectName exchange property replaces this option, and a header of the same name replaces both. |  | String |
| **operation** (producer) | 

The operation that the producer performs. The CamelAlibabaOssOperation exchange property replaces this option, and a header of the same name replaces both.

Enum values:

-   listBuckets
    
-   listObjects
    
-   putObject
    
-   getObject
    
-   deleteObject
    
-   copyObject
    
-   headObject
    





 |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **ossClient** (advanced) | **Autowired** To use a custom com.aliyun.sdk.service.oss2.OSSClient. When this option is set or autowired, the region, endpoint, accessKey, secretKey, and serviceKeys options are not used. The Camel endpoint does not close a client that is set or autowired. |  | OSSClient |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds before the next poll. | 500 | long |
| **greedy** (scheduler) | If greedy is enabled, then the ScheduledPollConsumer will run immediately again, if the previous run polled 1 or more messages. | false | boolean |
| **healthCheckMaxPollDuration** (scheduler) | How long a poll may run before the health check of the consumer reports DOWN. The health check is otherwise based on the polls that are done, so it stays UP while a poll hangs, for example on a read without timeout from a connection that went silent. A poll includes routing the messages it polled, so set this above the longest poll you expect. The poll is not interrupted. The value is in millis (not affected by timeUnit). The default 0 turns this off. | 0 | long |
| **initialDelay** (scheduler) | Milliseconds before the first poll starts. | 1000 | long |
| **repeatCount** (scheduler) | Specifies a maximum limit of number of fires. So if you set it to 1, the scheduler will only fire once. If you set it to 5, it will only fire five times. A value of zero or negative means fire forever. | 0 | long |
| **runLoggingLevel** (scheduler) | 

The consumer logs a start/complete log line when it polls. This option allows you to configure the logging level for that.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | TRACE | LoggingLevel |
| **scheduledExecutorService** (scheduler) | Allows for configuring a custom/shared thread pool to use for the consumer. By default each consumer has its own single threaded thread pool. This option allows you to share a thread pool among multiple consumers. |  | ScheduledExecutorService |
| **scheduler** (scheduler) | The scheduler that fires the polls of the consumer: none (the default) uses the built-in scheduler of the consumer, spring or quartz uses the scheduler of camel-spring or camel-quartz, and a reference such as #myScheduler uses a custom org.apache.camel.spi.ScheduledPollConsumerScheduler from the registry. With a scheduler other than none, the options initialDelay, useFixedDelay, timeUnit and scheduledExecutorService may not be in use. | none | Object |
| **schedulerProperties** (scheduler) | To configure additional properties when using a custom scheduler or any of the Quartz, Spring based scheduler. This is a multi-value option with prefix: scheduler. |  | Map |
| **startScheduler** (scheduler) | Whether the scheduler should be auto started. | true | boolean |
| **timeUnit** (scheduler) | 

Time unit for initialDelay and delay options.

Enum values:

-   NANOSECONDS
    
-   MICROSECONDS
    
-   MILLISECONDS
    
-   SECONDS
    
-   MINUTES
    
-   HOURS
    
-   DAYS
    





 | MILLISECONDS | TimeUnit |
| **useFixedDelay** (scheduler) | Controls if fixed delay or fixed rate is used. See ScheduledExecutorService in JDK for details. | true | boolean |
| **accessKey** (security) | The AccessKey ID of the AccessKey pair for Object Storage Service. If not set, the accessKey of the serviceKeys option is used. |  | String |
| **secretKey** (security) | The AccessKey secret of the AccessKey pair for Object Storage Service. If not set, the secretKey of the serviceKeys option is used. |  | String |
| **serviceKeys** (security) | The AccessKey pair as an org.apache.camel.component.alibaba.common.models.ServiceKeys. Its accessKey and its secretKey are each used when the option of the same name is not set. |  | ServiceKeys |

## Message Headers

The Alibaba Object Storage Service (OSS) component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAlibabaOssOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#OPERATION) | 
The operation that the producer performs. An exchange property of the same name replaces the operation option, and this header replaces both.

Enum values:

-   listBuckets
    
-   listObjects
    
-   putObject
    
-   getObject
    
-   deleteObject
    
-   copyObject
    
-   headObject
    





 |  | String |
| **CamelAlibabaOssBucketName** (producer) Constant: [`BUCKET_NAME`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#BUCKET_NAME) | The name of the bucket for the producer, or of the destination bucket for copyObject. An exchange property of the same name replaces the bucketName option, and this header replaces both. |  | String |
| **CamelAlibabaOssObjectName** (producer) Constant: [`OBJECT_NAME`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#OBJECT_NAME) | The name of the object, or of the destination object for copyObject. An exchange property of the same name replaces the objectName option, and this header replaces both. |  | String |
| **CamelAlibabaOssSourceBucketName** (producer) Constant: [`SOURCE_BUCKET_NAME`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#SOURCE_BUCKET_NAME) | The name of the source bucket for copyObject, which requires it. If this header is not set, the producer uses an exchange property of the same name. |  | String |
| **CamelAlibabaOssSourceObjectName** (producer) Constant: [`SOURCE_OBJECT_NAME`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#SOURCE_OBJECT_NAME) | The name of the source object for copyObject, which requires it. If this header is not set, the producer uses an exchange property of the same name. |  | String |
| **CamelAlibabaOssPrefix** (producer) Constant: [`PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#PREFIX) | The prefix of the names of the objects that listObjects returns. An exchange property of the same name replaces the prefix option for the producer, and this header replaces both. |  | String |
| **CamelAlibabaOssMaxKeys** (producer) Constant: [`MAX_KEYS`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#MAX_KEYS) | The maximum number of objects that listObjects returns. The producer asks for at most 999 objects per request. An exchange property of the same name replaces the maxKeys option, and this header replaces both. |  | Integer |
| **CamelAlibabaOssContinuationToken** (producer) Constant: [`CONTINUATION_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#CONTINUATION_TOKEN) | The continuation token from which listObjects starts. The CamelAlibabaOssNextContinuationToken header of an earlier listObjects holds it. If this header is not set, the producer uses an exchange property of the same name. |  | String |
| **CamelAlibabaOssNextContinuationToken** (producer) Constant: [`NEXT_CONTINUATION_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#NEXT_CONTINUATION_TOKEN) | The continuation token for the next objects, to set as the CamelAlibabaOssContinuationToken header of the next listObjects. The producer sets it for listObjects when more objects match, and removes it otherwise. |  | String |
| **CamelAlibabaOssObjectBucket** (common) Constant: [`OBJECT_BUCKET`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#OBJECT_BUCKET) | The name of the bucket of the object. The consumer sets it for a consumed object, and the producer for getObject. The producer does not read it. |  | String |
| **CamelAlibabaOssObjectKey** (common) Constant: [`OBJECT_KEY`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#OBJECT_KEY) | The key that the object is stored under. The consumer sets it for a consumed object, and the producer for getObject. The producer does not read it. |  | String |
| **CamelAlibabaOssLastModified** (common) Constant: [`LAST_MODIFIED`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#LAST_MODIFIED) | The date and time that the object was last modified. The consumer sets it for a consumed object, and the producer for getObject. The consumer and getObject set it to null when they get no time that they can read. |  | Date |
| **CamelAlibabaOssETag** (common) Constant: [`ETAG`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#ETAG) | The entity tag (ETag) of the object, which identifies its content. It is the MD5 hash of the content only for an object created by PutObject. The consumer sets it for a consumed object, and the producer for getObject. |  | String |
| **CamelAlibabaOssContentMD5** (common) Constant: [`CONTENT_MD5`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#CONTENT_MD5) | The 128-bit Base64-encoded digest of the object. The consumer sets it for a consumed object, and the producer for getObject. |  | String |
| **CamelAlibabaOssObjectType** (common) Constant: [`OBJECT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#OBJECT_TYPE) | The value is folder for an object whose key ends with a slash, and file for each other object. The consumer sets it for a consumed object, and the producer for getObject. |  | String |
| **CamelAlibabaOssContentLength** (common) Constant: [`CONTENT_LENGTH`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#CONTENT_LENGTH) | The content length of the object in bytes, as the service reports it. The consumer sets it for a consumed object, and the producer for getObject. The consumer and getObject set it to null when the service reports no content length. |  | Long |
| **CamelAlibabaOssContentType** (common) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#CONTENT_TYPE) | The content type of the object. The consumer sets it for a consumed object, and the producer for getObject. putObject stores it as the content type of the object. When it is not set, the SDK client derives the content type from the extension of the object name by default. |  | String |
| **CamelAlibabaOssContentEncoding** (common) Constant: [`CONTENT_ENCODING`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#CONTENT_ENCODING) | The content encoding of the object, for example gzip. The consumer sets it for a consumed object, and the producer for getObject. putObject stores it with the object. |  | String |
| **CamelAlibabaOssContentDisposition** (common) Constant: [`CONTENT_DISPOSITION`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#CONTENT_DISPOSITION) | The content disposition of the object, for example attachment. The consumer sets it for a consumed object, and the producer for getObject. putObject stores it with the object. |  | String |
| **CamelAlibabaOssCacheControl** (common) Constant: [`CACHE_CONTROL`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#CACHE_CONTROL) | The cache control of the object, for example no-cache. The consumer sets it for a consumed object, and the producer for getObject. putObject stores it with the object. |  | String |
| **CamelAlibabaOssMetadata** (common) Constant: [`METADATA`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#METADATA) | The user metadata of the object, as a Map of names and text values. A name has no x-oss-meta- prefix. The consumer sets it for a consumed object, and the producer for getObject. putObject stores it with the object. |  | Map |
| **CamelFileName** (common) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-oss/latest/org/apache/camel/component/alibaba/oss/constants/OSSHeaders.html#FILE_NAME) | The name of the object. The consumer sets it for a consumed object, and the producer for getObject. Without an object name, putObject can take the folders of a file of the file component from it. |  | String |

## Message Body

The message body at each side of the Alibaba Object Storage Service (OSS) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `bytes` (`byte[]`) | 
The content of the object as a byte array, one message per object, with its bucket, key and metadata in headers. With includeBody=false the stream of the content of the object, which is closed when the exchange is done.

-   With `includeBody=false`: `stream`
    





 |
| **Producer input** | `any` | 

The content to upload for putObject: text, bytes, a stream or a file. Without objectName, putObject stores a java.io.File or a GenericFile of the file component under its file name. For that GenericFile, the CamelFileName header can add its folders in front of that name. A Map, a List or a POJO fails: marshal it first. The other operations do not read the body, they take their input from options and headers.

-   With `operation=putObject`: `text`, `bytes`, `stream` or `file`
    





 |
| **Producer output** | `map` | 

A Map of the result for putObject, deleteObject, copyObject and headObject, such as the eTag and the status code. getObject gives the content of the object as a byte array with its metadata in headers, or as a stream with includeBody=false, listObjects and listBuckets a List of a Map per object or bucket.

-   With `operation=getObject`: `bytes` or `stream`
    
-   With `operation=listObjects`: `list` (`java.util.List<java.util.Map<String, Object>>`)
    
-   With `operation=listBuckets`: `list` (`java.util.List<java.util.Map<String, Object>>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### List of Supported OSS Operations

-   listBuckets
    
-   listObjects - `bucketName` parameter is **required**
    
-   putObject - `bucketName` and `objectName` parameters are **required** (a file can go without `objectName`, [see below](#_a_file_without_an_object_name))
    
-   getObject - `bucketName` and `objectName` parameters are **required** (the body is a `byte[]`, or [a stream](#_the_content_of_an_object_as_a_stream))
    
-   deleteObject - `bucketName` and `objectName` parameters are **required**
    
-   copyObject - source and destination bucket/object names are **required**
    
-   headObject - `bucketName` and `objectName` parameters are **required**
    

The producer has no default operation. It takes the operation from the `CamelAlibabaOssOperation` header, else from the exchange property of the same name, else from the `operation` option. When none of them has a value, the producer fails with the message `Operation name not found`.

### A file without an object name

Without an object name, `putObject` stores a `java.io.File` under its file name. It does the same for a file of the `file` component. For such a file, the `CamelFileName` header can add its folders in front of that name. For that, the header must be a relative path whose last part is the name of the file. A header with an empty part, or with a part `.` or `..`, does not count. So a route from `file:inbox?recursive=true` stores the file `one/report.csv` of that folder under `one/report.csv`. To store such a file under its name only, set the `CamelAlibabaOssObjectName` header to the value of the `CamelFileNameOnly` header. With the `preMove` option of the `file` component, the body is the moved `java.io.File`. So `putObject` stores it under the name of the moved file, without its folders. Each other body needs an object name.

### The metadata of an object

Five headers describe an object and its content:

-   `CamelAlibabaOssContentType`: the content type
    
-   `CamelAlibabaOssContentEncoding`: the content encoding, for example `gzip`
    
-   `CamelAlibabaOssContentDisposition`: the content disposition
    
-   `CamelAlibabaOssCacheControl`: the cache control
    
-   `CamelAlibabaOssMetadata`: the user metadata, as a `Map` of names and text values
    

The consumer and `getObject` set them from the object. For a value that the object does not have, the header is an empty text, and the `Map` is empty. `putObject` stores each of the five values whose header is not empty or blank. For the content type, the SDK client otherwise derives it from the extension of the object name by default. So a route from the consumer or `getObject` to `putObject` keeps these values. Before `putObject`, a route that changed the content of an object sets or removes each header that no longer fits. For example, a route that decompresses an object removes the `CamelAlibabaOssContentEncoding` header. A route that stores an object under a name with another extension sets or removes the `CamelAlibabaOssContentType` header. The same holds for a route that stores other content after it read an object. A `CamelAlibabaOssMetadata` header that is not empty or blank must be a `Map`. Each of its entries needs a name and a value. If not, the put fails, and it sends no request. The `Map` of `headObject` has the same five values, under the keys `contentType`, `contentEncoding`, `contentDisposition`, `cacheControl` and `metadata`.

### The time of the last change of an object

The consumer and `getObject` set the `CamelAlibabaOssLastModified` header from the object. It is a `java.util.Date`, or null when the component gets no time that it can read. When it is null, the default merge of `pollEnrich` can bring back the value of an object that the route read before. The `Map` of `headObject` and of `copyObject`, and the `Map` of each object of `listObjects`, have this time under the key `lastModified`, also as a `java.util.Date` or null. A route can format the value with the `date` function of the Simple language, as in `${date:header.CamelAlibabaOssLastModified:yyyy-MM-dd}`. It can also compare the value with another date, as in `${header.CamelAlibabaOssLastModified} > ${date:now-24h}`. A comparison of the value with a text can give a wrong answer without an error.

### Listing buckets and objects

`listBuckets` returns every bucket, and `listObjects` returns every matching object, or at most `maxKeys` of them. When more objects match, `listObjects` sets the `CamelAlibabaOssNextContinuationToken` header. Set its value as the `CamelAlibabaOssContinuationToken` header of the next `listObjects` to list the next objects.

### The result of each operation

`getObject` gives the content of the object as the body, and sets the headers of the object. Each other operation replaces the body with its result:

 
| Operation | Body |
| --- | --- |
| `putObject` | A `Map` with the keys `bucketName`, `objectKey`, `eTag`, `contentMd5`, `versionId` and `statusCode` |
| `copyObject` | A `Map` with the keys `eTag`, `lastModified`, `statusCode` and `requestId` |
| `headObject` | A `Map` with the keys `eTag`, `contentLength`, `contentType`, `contentEncoding`, `contentDisposition`, `cacheControl`, `contentMd5`, `lastModified`, `storageClass`, `metadata`, `statusCode` and `requestId` |
| `deleteObject` | A `Map` with the keys `statusCode`, `requestId`, `deleteMarker` and `versionId` |
| `listObjects` | A `List` with one `Map` for each object, with the keys `bucketName`, `objectKey`, `size`, `eTag` and `lastModified` |
| `listBuckets` | A `List` with one `Map` for each bucket, with the keys `name`, `region` and `storageClass` |

A `Map` has each of its keys, also when the value is null. A route that still needs its body after such an operation can store it first, for example in a variable.

### Consumer

The consumer polls objects from a bucket using `listObjectsV2`, gets each object, and optionally deletes objects after they have been processed when `deleteAfterRead` is enabled. The consumer deletes the object it consumed, whatever the route does with the headers of the message. A failed delete goes to the exception handler of the consumer. Without `deleteAfterRead`, the consumer deletes nothing, so a later poll can consume an object again. The consumer sets the bucket of the object in the `CamelAlibabaOssObjectBucket` header, and its key in the `CamelAlibabaOssObjectKey` header. A producer after the consumer uses the bucket of its own endpoint. To write to another bucket, a route can also set the `CamelAlibabaOssBucketName` header. To store a consumed object under its own name, a route can set the `CamelAlibabaOssObjectName` header to the value of the `CamelAlibabaOssObjectKey` header.

The consumer gets each listed object right before it routes the exchange of the object. A consumer that stops during a poll gets no further object of that poll, unless `shutdownRunningTask` is `CompleteAllTasks`.

The batch properties count the listed objects, other than folders and objects that an earlier exchange still processes. The consumer skips an object that no longer exists, or that it fails to get, but counts it in `CamelBatchSize`. A skipped object leaves a gap in `CamelBatchIndex`, and if it is last, no exchange of the poll has `CamelBatchComplete=true`.

The body of the exchange of an object is a `byte[]`, or with `includeBody=false` a stream, [see below](#_the_content_of_an_object_as_a_stream).

### The content of an object as a stream

By default (`includeBody=true`), the consumer and `getObject` read the content of an object into a `byte[]`, which is the body. So an object needs at least as much memory as its size. The component does not read an object whose `Content-Length` header gives more than 2147483639 bytes, which is just under 2 GiB, into a `byte[]`: get such an object with `includeBody=false`. Without that header, there is no such check, and the read of a large object can fail with an `OutOfMemoryError`.

With `includeBody=false`, the body is the `InputStream` of the content of the object instead. The component closes the stream when the exchange is done. Stream caching, which is enabled by default, would still read the stream into memory: to keep large objects out of memory, disable stream caching for the route, as in the examples below, or enable the spooling of stream caching to disk. Without stream caching, a route can read the stream only once.

An EIP such as `split` or `circuitBreaker` runs the steps of its block on a copy of the exchange. The component can then close the stream of a `getObject` in that block before the step after the block, so read the stream inside the block. After an `enrich` of the `getObject` endpoint, the steps after the `enrich` can read the stream. An `enrich` of a route that calls `getObject` can return a stream that is closed already. A call of a `ProducerTemplate` can return a stream that is closed already. When the template needs the content, keep the default `includeBody=true`.

When the exchange is done, the component aborts the stream before it closes it. So it does not download the rest of an object that the route did not read to its end. The SDK drops the connection of such a stream, and does not use it again. With the default HTTP client of the SDK, this needs version 0.6.2 or later of `alibabacloud-oss-v2`. An older version still reads the rest of the object on the abort. A route that closes the stream itself before its end still downloads the rest of the object. The HTTP client of the SDK reads the rest to reuse the connection.

## Examples

### Put an object

-   Java
    
-   YAML
    

```java
from("direct:start")
  .setBody(constant("Hello OSS"))
  .setHeader("CamelAlibabaOssObjectName", constant("hello.txt"))
  .to("alibaba-oss:my-bucket?operation=putObject&region=cn-hangzhou&accessKey=xxx&secretKey=yyy");
```

In YAML, the object name is the `objectName` option, which the producer uses when the header is not set:

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setBody:
            expression:
              constant:
                expression: Hello OSS
        - to:
            uri: alibaba-oss:my-bucket
            parameters:
              operation: putObject
              objectName: hello.txt
              region: cn-hangzhou
              accessKey: "{{alibaba.access-key}}"
              secretKey: "{{alibaba.secret-key}}"
```

`putObject` replaces the body with the `Map` of its result, [see above](#_the_result_of_each_operation).

### Consume objects from a bucket

-   Java
    
-   YAML
    

```java
from("alibaba-oss:my-bucket?region=cn-hangzhou&accessKey=xxx&secretKey=yyy&deleteAfterRead=true")
  .to("log:output");
```

```yaml
- route:
    from:
      uri: alibaba-oss:my-bucket
      parameters:
        region: cn-hangzhou
        accessKey: "{{alibaba.access-key}}"
        secretKey: "{{alibaba.secret-key}}"
        deleteAfterRead: true
      steps:
        - to:
            uri: log:output
```

### Consume large objects as streams

With `includeBody=false` and stream caching disabled for the route, the file producer writes the stream of each object to a file named after its key, without reading the object into memory:

-   Java
    
-   YAML
    

```java
from("alibaba-oss:my-bucket?region=cn-hangzhou&accessKey=xxx&secretKey=yyy&includeBody=false")
  .streamCache(false)
  .to("file:/data/objects");
```

```yaml
- route:
    streamCache: false
    from:
      uri: alibaba-oss:my-bucket
      parameters:
        region: cn-hangzhou
        accessKey: "{{alibaba.access-key}}"
        secretKey: "{{alibaba.secret-key}}"
        includeBody: false
      steps:
        - to:
            uri: file:/data/objects
```

### Get a large object as a stream

With `includeBody=false` and stream caching disabled for the route, `getObject` gives the stream of the object, and the file producer writes it to a file named after its key, without reading the object into memory:

-   Java
    
-   YAML
    

```java
from("direct:download")
  .streamCache(false)
  .to("alibaba-oss:my-bucket?operation=getObject&objectName=backup.zip&region=cn-hangzhou&accessKey=xxx&secretKey=yyy&includeBody=false")
  .to("file:/data/objects");
```

```yaml
- route:
    streamCache: false
    from:
      uri: direct:download
      steps:
        - to:
            uri: alibaba-oss:my-bucket
            parameters:
              operation: getObject
              objectName: backup.zip
              region: cn-hangzhou
              accessKey: "{{alibaba.access-key}}"
              secretKey: "{{alibaba.secret-key}}"
              includeBody: false
        - to:
            uri: file:/data/objects
```