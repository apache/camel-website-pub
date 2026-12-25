# Spring Batch

**Since Camel 2.10**

**Only producer is supported**

The Spring Batch component and support classes provide integration bridge between Camel and [Spring Batch](https://spring.io/projects/spring-batch) infrastructure.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-spring-batch</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

spring-batch:jobName\[?options\]

Where **jobName** represents the name of the Spring Batch job. When a `jobRegistry` is set (on the endpoint or the component), the job is looked up in that `JobRegistry` first; a job that is not in it, or every job when no `JobRegistry` is set, is looked up in the Camel registry as a `Job` bean.

The **jobName** path is part of the URI syntax and must be given, but its value is not used when the endpoint has `jobFromHeader=true`: the job is then taken from the `CamelSpringBatchJobName` header of each message.

> **Warning**
> This component can only be used to define producer endpoints, which means that you cannot use the Spring Batch component in a `from()` statement.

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

The Spring Batch component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **jobLauncher** (producer) | **Autowired** **Deprecated** The JobLauncher that runs the jobs of all endpoints with JobLauncher.run, unless an endpoint sets its own jobOperator or jobLauncher, or the component sets a jobOperator. When not set, the component uses the single JobLauncher of the registry, or else the bean named jobLauncher (a JobOperator bean is also a JobLauncher). Deprecation note: Use jobOperator, JobLauncher is deprecated for removal in Spring Batch 6. |  | JobLauncher |
| **jobOperator** (producer) | The JobOperator that starts the jobs of all endpoints with JobOperator.start, unless an endpoint sets its own jobOperator or jobLauncher. Only used when it is set: it is not autowired, and it is used instead of the jobLauncher of the component. Note that JobOperator.start of Spring Batch ignores the job parameters (the message headers) of a job that has a JobParametersIncrementer, and starts the next instance of that job instead. |  | JobOperator |
| **jobRegistry** (producer) | **Autowired** The JobRegistry in which the endpoints look up the job by its name, unless an endpoint sets its own. A job that is not in it, or every job when no JobRegistry is set, is looked up in the Camel registry as a Job bean. |  | JobRegistry |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Spring Batch endpoint is configured using URI syntax:

spring-batch:jobName

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **jobName** (producer) | **Required** The name of the Spring Batch job to launch. When the endpoint starts, the job is looked up in the jobRegistry, when one is set, and else in the Camel registry as a Job bean; the endpoint fails to start when the job is not found. Not used when jobFromHeader is true. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **jobFromHeader** (producer) | Whether the producer takes the name of the job to launch from the CamelSpringBatchJobName header of each message instead of the jobName path, and looks the job up for every message. The exchange fails when the header is missing. When false, that header is ignored. | false | boolean |
| **jobLauncher** (producer) | **Deprecated** The JobLauncher that runs the job with JobLauncher.run, instead of the jobOperator or jobLauncher of the component. Only used when no jobOperator is set on the endpoint. When the endpoint and the component set no jobOperator and no jobLauncher, the endpoint uses the single JobLauncher of the registry (a JobOperator bean is also a JobLauncher), and fails to start when there is none or more than one. Deprecation note: Use jobOperator, JobLauncher is deprecated for removal in Spring Batch 6. |  | JobLauncher |
| **jobOperator** (producer) | The JobOperator that starts the job with JobOperator.start, instead of the jobLauncher of the endpoint and the jobOperator or jobLauncher of the component. Only used when it is set. Note that JobOperator.start of Spring Batch ignores the job parameters (the message headers) of a job that has a JobParametersIncrementer, and starts the next instance of that job instead. |  | JobOperator |
| **jobRegistry** (producer) | The JobRegistry in which the job is looked up by its name, instead of the jobRegistry of the component. A job that is not in it is looked up in the Camel registry as a Job bean. |  | JobRegistry |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Headers

The Spring Batch component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelSpringBatchJobName** (producer) Constant: [`JOB_NAME`](https://javadoc.io/doc/org.apache.camel/camel-spring-batch/latest/org/apache/camel/component/spring/batch/SpringBatchConstants.html#JOB_NAME) | The name of the Spring Batch job to launch for this message, looked up like the jobName path. Only read when the endpoint has jobFromHeader=true. Like every other header, it is also passed to the job as a job parameter. |  | String |
| **SPRING\_BATCH\_JOB\_EVENT\_TYPE** (producer) Constant: [`JOB_EVENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-spring-batch/latest/org/apache/camel/component/spring/batch/SpringBatchConstants.html#JOB_EVENT_TYPE) | 
Whether the JobExecution in the body is sent before the job runs (BEFORE) or after it ran (AFTER). Set by the CamelJobExecutionListener on the message that it sends to its endpoint, not by a spring-batch endpoint.

Enum values:

-   BEFORE
    
-   AFTER
    





 |  | String |

## Message Body

The message body at each side of the Spring Batch component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The body is not read: the job parameters are the message headers (Date, Long and Double values as such, other values as text; headers with a null value are skipped). |
| **Producer output** | `pojo` (`org.springframework.batch.core.job.JobExecution`) | The JobExecution of the launched job, with its status and exit status; the headers stay as they were. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

When the Spring Batch component receives the message, it triggers the job execution. The job runs with `JobLauncher.run(job, jobParameters)` of the first `org.springframework.batch.core.launch.JobLauncher` of:

-   the `jobLauncher` option of the endpoint, such as `jobLauncher=#myJobLauncher`.
    
-   the `jobLauncher` option of the component, or else the bean named `jobLauncher` in the registry.
    
-   the single `JobLauncher` bean of the registry.
    

When none of these gives a `JobLauncher` (also when the registry has more than one, and none of them is named `jobLauncher`), the endpoint fails to start. A `JobOperator` is also a `JobLauncher` in Spring Batch 6, so a `JobOperator` bean of the registry (such as the `jobOperator` that Spring Boot registers) is found this way, and runs the job with `JobLauncher.run`.

When the `jobOperator` option is set, on the endpoint (such as `jobOperator=#myJobOperator`) or on the component, the job is started with `JobOperator.start(job, jobParameters)` of that `org.springframework.batch.core.launch.JobOperator` instead. The `jobOperator` of the endpoint comes first, then the `jobLauncher` of the endpoint, then the `jobOperator` of the component, then the `jobLauncher` of the component. The `jobOperator` option is only used when it is set: it is not autowired, and a `JobOperator` bean of the registry is not used as `jobOperator`.

> **Important**
> `JobOperator.start` of Spring Batch ignores the job parameters (the message headers) of a job that has a `JobParametersIncrementer`, and starts the next instance of that job instead (Spring Batch logs a warning). `JobLauncher.run` uses the job parameters of the message.

> **Note**
> `JobLauncher` is deprecated for removal in Spring Batch 6, and so is the `jobLauncher` option. Use `jobOperator` instead.

The registry is the one of the `CamelContext`. The beans of a Spring application context, such as the `jobOperator` that `@EnableBatchProcessing` registers, are only in it when Camel runs in that Spring application context (Camel Spring Boot or camel-spring).

All headers found in the message are passed to the job as job parameters. `Long`, `Double` and `java.util.Date` values are added as such to the `org.springframework.batch.core.job.parameters.JobParametersBuilder`, other data types are converted to Strings. Headers with a `null` value are skipped, as Spring Batch does not accept a job parameter without a value.

By default, the job to launch is the one named in the endpoint URI. To pick the job per message, set `jobFromHeader=true` on the endpoint and put the job name in the `CamelSpringBatchJobName` header. The exchange then fails when that header is missing. Without `jobFromHeader=true` that header is ignored when choosing the job.

## Examples

Triggering the Spring Batch job execution:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:startBatch")
    .to("spring-batch:myJob");
```

```xml
<route>
  <from uri="direct:startBatch"/>
  <to uri="spring-batch:myJob"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:startBatch
      steps:
        - to:
            uri: spring-batch:myJob
```

Triggering the Spring Batch job execution with the `JobOperator` set explicitly.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:startBatch")
    .to("spring-batch:myJob?jobOperator=#myJobOperator");
```

```xml
<route>
  <from uri="direct:startBatch"/>
  <to uri="spring-batch:myJob?jobOperator=#myJobOperator"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:startBatch
      steps:
        - to:
            uri: spring-batch:myJob
            parameters:
              jobOperator: "#myJobOperator"
```

The `JobExecution` instance returned by the `JobOperator` (or `JobLauncher`) becomes the body of the message; the headers stay as they were. You can use the `JobExecution` instance to perform some operations using the Spring Batch API directly.

_Java-only: accessing JobExecution from MockEndpoint_

```java
from("direct:startBatch").to("spring-batch:myJob").to("mock:JobExecutions");
...
MockEndpoint mockEndpoint = ...;
JobExecution jobExecution = mockEndpoint.getExchanges().get(0).getIn().getBody(JobExecution.class);
BatchStatus currentJobStatus = jobExecution.getStatus();
```

### Support classes

Apart from the Component, Camel Spring Batch provides also support classes, which can be used to hook into Spring Batch infrastructure.

#### CamelItemReader

`CamelItemReader` can be used to read batch data directly from the Camel infrastructure.

For example, the snippet below is configuring Spring Batch to read data from JMS queue.

_XML-only: Spring Batch job with CamelItemReader bean_

```xml
<bean id="camelReader" class="org.apache.camel.component.spring.batch.support.CamelItemReader">
  <constructor-arg ref="consumerTemplate"/>
  <constructor-arg value="jms:dataQueue"/>
</bean>

<batch:job id="myJob">
  <batch:step id="step">
    <batch:tasklet>
      <batch:chunk reader="camelReader" writer="someWriter" commit-interval="100"/>
    </batch:tasklet>
  </batch:step>
</batch:job>
```

#### CamelItemWriter

`CamelItemWriter` has similar purpose as `CamelItemReader`, but it is dedicated to write chunk of the processed data.

For example, the snippet below is configuring Spring Batch to read data from JMS queue.

_XML-only: Spring Batch job with CamelItemWriter bean_

```xml
<bean id="camelwriter" class="org.apache.camel.component.spring.batch.support.CamelItemWriter">
  <constructor-arg ref="producerTemplate"/>
  <constructor-arg value="jms:dataQueue"/>
</bean>

<batch:job id="myJob">
  <batch:step id="step">
    <batch:tasklet>
      <batch:chunk reader="someReader" writer="camelwriter" commit-interval="100"/>
    </batch:tasklet>
  </batch:step>
</batch:job>
```

#### CamelItemProcessor

`CamelItemProcessor` is the implementation of Spring Batch `org.springframework.batch.item.ItemProcessor` interface. The latter implementation relays on the [Request Reply pattern](eips/requestReply-eip.md) to delegate the processing of the batch item to the Camel infrastructure. The item to process is sent to the Camel endpoint as the body of the message.

For example, the snippet below performs simple processing of the batch item using the [Direct endpoint](direct-component.md) and the [Simple expression language](languages/simple-language.md).

_XML-only: Spring Batch job with CamelItemProcessor and Camel route_

```xml
<camel:camelContext>
  <camel:route>
    <camel:from uri="direct:processor"/>
    <camel:setExchangePattern pattern="InOut"/>
    <camel:setBody>
      <camel:simple>Processed ${body}</camel:simple>
    </camel:setBody>
  </camel:route>
</camel:camelContext>

<bean id="camelProcessor" class="org.apache.camel.component.spring.batch.support.CamelItemProcessor">
  <constructor-arg ref="producerTemplate"/>
  <constructor-arg value="direct:processor"/>
</bean>

<batch:job id="myJob">
  <batch:step id="step">
    <batch:tasklet>
      <batch:chunk reader="someReader" writer="someWriter" processor="camelProcessor" commit-interval="100"/>
    </batch:tasklet>
  </batch:step>
</batch:job>
```

#### CamelJobExecutionListener

`CamelJobExecutionListener` is the implementation of the `org.springframework.batch.core.listener.JobExecutionListener` interface sending job execution events to the Camel endpoint.

The `org.springframework.batch.core.job.JobExecution` instance produced by the Spring Batch is sent as a body of the message. To distinguish between before- and after-callbacks `SPRING_BATCH_JOB_EVENT_TYPE` header is set to the `BEFORE` or `AFTER` value.

The example snippet below sends Spring Batch job execution events to the JMS queue.

_XML-only: Spring Batch job with CamelJobExecutionListener_

```xml
<bean id="camelJobExecutionListener" class="org.apache.camel.component.spring.batch.support.CamelJobExecutionListener">
  <constructor-arg ref="producerTemplate"/>
  <constructor-arg value="jms:batchEventsBus"/>
</bean>

<batch:job id="myJob">
  <batch:step id="step">
    <batch:tasklet>
      <batch:chunk reader="someReader" writer="someWriter" commit-interval="100"/>
    </batch:tasklet>
  </batch:step>
  <batch:listeners>
    <batch:listener ref="camelJobExecutionListener"/>
  </batch:listeners>
</batch:job>
```