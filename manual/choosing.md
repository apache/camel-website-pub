# Which One Should I Use?

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel often has several components, languages or data formats for the same job. This page helps you to pick one. Where a row says that it is the default, start with it. Take another one only when its reason is yours.

## HTTP

To call an HTTP server:

 
| Use | When |
| --- | --- |
| [http](../components/4.22.x/http-component.md) | The default. It is based on Apache HttpClient. |
| [vertx-http](../components/4.22.x/vertx-http-component.md) | Many calls at the same time: a call does not block a thread. Or Vert.x is in your application already. |
| [rest-openapi](../components/4.22.x/rest-openapi-component.md) | You have the OpenAPI specification of the server, and want to call an operation by its name. |

To serve HTTP:

 
| Use | When |
| --- | --- |
| [Rest DSL](rest-dsl.md) | A REST API with several operations. It uses one of the components below, by default `platform-http`. |
| [platform-http](../components/4.22.x/platform-http-component.md) | The default for a single endpoint. It uses the HTTP server that your runtime has already: of Spring Boot, Quarkus or Camel Main. |
| [servlet](../components/4.22.x/servlet-component.md) | You deploy a WAR file to a servlet container. |
| [netty-http](../components/4.22.x/netty-http-component.md), [undertow](../components/4.22.x/undertow-component.md), [jetty](../components/4.22.x/jetty-component.md) | You need a server of its own, next to the one of the runtime, or a feature of exactly this server. |

## Message brokers

 
| Use | When |
| --- | --- |
| [jms](../components/4.22.x/jms-component.md) | The default for a broker with a JMS client, such as ActiveMQ Artemis or IBM MQ. It uses Spring JMS, also outside of Spring Boot. |
| [activemq6](../components/4.22.x/activemq6-component.md), [activemq](../components/4.22.x/activemq-component.md) | ActiveMQ Classic: `activemq6` for version 6, `activemq` for version 5. |
| [sjms2](../components/4.22.x/sjms2-component.md) | You do not want the Spring libraries. `sjms` is the same for clients of the old JMS 1.1. |
| [amqp](../components/4.22.x/amqp-component.md) | The broker speaks AMQP 1.0, such as Azure Service Bus or Artemis. |
| [spring-rabbitmq](../components/4.22.x/spring-rabbitmq-component.md) | RabbitMQ. |
| [kafka](../components/4.22.x/kafka-component.md) | Apache Kafka. |
| [paho-mqtt5](../components/4.22.x/paho-mqtt5-component.md) | A broker for sensors and other small devices, with the protocol MQTT. [hivemq](../components/next/hivemq-component.md) also speaks the older MQTT 3.1.1. |
| [nats](../components/4.22.x/nats-component.md), [pulsar](../components/4.22.x/pulsar-component.md), [rocketmq](../components/4.22.x/rocketmq-component.md), [iggy](../components/4.22.x/iggy-component.md) | The broker with the same name. |

## Files on another machine

 
| Use | When |
| --- | --- |
| [sftp](../components/4.22.x/sftp-component.md) | The default for SSH servers. |
| [mina-sftp](../components/4.22.x/mina-sftp-component.md) | The server wants modern ciphers or host keys. The options are the same, only the name in the URI changes. It has no proxy and no Kerberos support. |
| [ftps](../components/4.22.x/ftps-component.md) | FTP over TLS. This is another protocol than SFTP. |
| [ftp](../components/4.22.x/ftp-component.md) | Only when the server has nothing else: FTP sends the password as plain text. |
| [smb](../components/4.22.x/smb-component.md) | A Windows or Samba share. |

## Relational databases

 
| Use | When |
| --- | --- |
| [sql](../components/4.22.x/sql-component.md) | The default. You write the SQL, with parameters from the message. It can also poll a table. |
| [sql-stored](../components/4.22.x/sql-stored-component.md) | You call a stored procedure. |
| [jpa](../components/4.22.x/jpa-component.md) | You have JPA entities, and want to store and load objects. |
| [mybatis](../components/4.22.x/mybatis-component.md), [jooq](../components/4.22.x/jooq-component.md) | Your application uses MyBatis or jOOQ already. |
| [jdbc](../components/4.22.x/jdbc-component.md) | The message body is the SQL statement. Never build it from the input of a user: that allows SQL injection. |

## Something that runs again and again

 
| Use | When |
| --- | --- |
| [timer](../components/4.22.x/timer-component.md) | Every so many seconds. |
| [scheduler](../components/4.22.x/scheduler-component.md) | The same with more options, such as several threads, or a longer delay when there was nothing to do. |
| [quartz](../components/4.22.x/quartz-component.md) | At a time, such as every Monday at 8, with a cron expression. With a database, only one instance of a cluster fires. |
| [cron](../components/4.22.x/cron-component.md) | A cron expression, without the choice of the implementation in the route. |

Files, databases and mailboxes need none of these: their consumers poll by themselves, see [Scheduled Polling](scheduled-polling.md).

## From one route to another

 
| Use | When |
| --- | --- |
| [direct](../components/4.22.x/direct-component.md) | The default. Like a method call: the same thread, and the caller gets the result. |
| [seda](../components/4.22.x/seda-component.md) | The caller goes on, another thread does the work. The messages wait in memory, and **are lost when the application stops hard**. |
| [disruptor](../components/4.22.x/disruptor-component.md) | Like `seda`, for many threads that send very many messages. |
| A broker, such as [jms](../components/4.22.x/jms-component.md) | No message may be lost, or the other route runs in another application. |

## Sending a message

 
| Use | When |
| --- | --- |
| [to](../components/4.22.x/eips/to-eip.md) | The endpoint is always the same. |
| [toD](../components/4.22.x/eips/toD-eip.md) | The URI has a value of the message in it. |
| [recipientList](../components/4.22.x/eips/recipientList-eip.md) | The message says to which endpoints it goes, one or many. |
| [multicast](../components/4.22.x/eips/multicast-eip.md) | A copy goes to each endpoint of a fixed list. |
| [wireTap](../components/4.22.x/eips/wireTap-eip.md) | A copy goes somewhere else, and the route does not wait. |
| [enrich](../components/4.22.x/eips/enrich-eip.md) | You need data of another system in the message you have. An aggregation strategy puts the two together. Without it, the answer replaces the body. |
| [pollEnrich](../components/4.22.x/eips/pollEnrich-eip.md) | The same, but the data must be fetched with a consumer: a file, or a message of a queue. |

## Reading a value from a message

  
| Use | When | Dependency |
| --- | --- | --- |
| [simple](../components/4.22.x/languages/simple-language.md) | Headers, variables, Java objects, conditions and text. Start here. | none |
| [jq](../components/4.22.x/languages/jq-language.md) | The body is JSON. It reads values and builds new JSON. | `camel-jq` |
| [jsonpath](../components/4.22.x/languages/jsonpath-language.md) | The body is JSON, and you know JSONPath. It only reads. | `camel-jsonpath` |
| [xpath](../components/4.22.x/languages/xpath-language.md) | The body is XML. | `camel-xpath` |
| [xquery](../components/4.22.x/languages/xquery-language.md) | The body is XML, and you build new XML. | `camel-saxon` |
| [groovy](../components/4.22.x/languages/groovy-language.md) | It needs some lines of code. | `camel-groovy` |
| [bean](../components/4.22.x/languages/bean-language.md) | It needs more than some lines. Write a Java method, and test it. | `camel-bean` |

With a filter, `jq` and `jsonpath` do not give the same. For the items with a quantity above 5 in

```json
{"items": [{"sku": "A1", "qty": 2}, {"sku": "B2", "qty": 9}]}
```

 
| Expression | Result |
| --- | --- |
| `.items[] | select(.qty > 5) | .sku` with jq | `B2` |
| `$.items[?(@.qty > 5)].sku` with jsonpath | a list, `[B2]` |

## Transforming a message

  
| From | To | Use |
| --- | --- | --- |
| JSON | JSON | [jq](../components/4.22.x/languages/jq-language.md). For large mappings [datasonnet](../components/4.22.x/languages/datasonnet-language.md), which also reads XML and CSV. [jolt](../components/4.22.x/jolt-component.md), [jslt](../components/4.22.x/jslt-component.md) and [jsonata](../components/4.22.x/jsonata-component.md) if you have such mappings already. |
| XML | XML | [xslt](../components/4.22.x/xslt-component.md), or [xslt-saxon](../components/4.22.x/xslt-saxon-component.md) for XSLT 2.0 and 3.0 |
| XML | JSON, and back | [xj](../components/4.22.x/xj-component.md) |
| Text | Java object, and back | A data format, see below |
| Java object | Another Java object | [mapstruct](../components/4.22.x/mapstruct-component.md), or a bean |
| Anything | Text, such as an e-mail | A [template engine](template-engines.md) |

## Data formats

  
| For | Use | Another one, when |
| --- | --- | --- |
| JSON | [jackson](../components/4.22.x/dataformats/jackson3-dataformat.md) | [gson](../components/4.22.x/dataformats/gson-dataformat.md) or [jsonb](../components/4.22.x/dataformats/jsonb-dataformat.md), when your classes have the annotations of this library |
| XML | [jaxb](../components/4.22.x/dataformats/jaxb-dataformat.md) | [jacksonXml](../components/4.22.x/dataformats/jacksonXml3-dataformat.md), when your classes have Jackson annotations |
| CSV | [csv](../components/4.22.x/dataformats/csv-dataformat.md) | [bindy](../components/4.22.x/dataformats/bindy-dataformat.md), to get objects of your class |
| Fixed length | [bindy](../components/4.22.x/dataformats/bindy-dataformat.md) | [beanio](../components/4.22.x/dataformats/beanio-dataformat.md), when the file has different kinds of lines, or the mapping must be outside of the code |
| One file, compressed | [gzipDeflater](../components/4.22.x/dataformats/gzipDeflater-dataformat.md) |  |
| Several files in one | [zipFile](../components/4.22.x/dataformats/zipFile-dataformat.md) | [tarFile](../components/4.22.x/dataformats/tarFile-dataformat.md). Not `zipDeflater`: it does not make a ZIP file. |
| Encrypted | [pgp](../components/4.22.x/dataformats/pgp-dataformat.md) | [crypto](../components/4.22.x/dataformats/crypto-dataformat.md), when both sides share a secret key |

The same CSV file with two orders, read in three ways:

 
| Data format | Body |
| --- | --- |
| `csv` | `[[id, amount], [A1, 5], [A2, 7]]`, the header is a line like the others |
| `csv` with `useMaps=true` | `[{id=A1, amount=5}, {id=A2, amount=7}]` |
| `bindy` with a class `Order` | `[Order[id=A1, amount=5], Order[id=A2, amount=7]]` |

## Remembering something

 
| Use | When |
| --- | --- |
| A [variable](variables.md) | Only until the end of this message. |
| [caffeine-cache](../components/4.22.x/caffeine-cache-component.md) | Each instance may have its own copy, and it may be lost at a restart. |
| [infinispan](../components/4.22.x/infinispan-component.md), [spring-redis](../components/4.22.x/spring-redis-component.md) | All instances share it. Take the server that you have. |
| [state-store](../components/next/state-store-component.md) | Only put, get and delete, and you want to change the store later without a change of the routes. |

## Handling errors

 
| Use | When |
| --- | --- |
| [onException](exception-clause.md) | The default: the same reaction to an exception wherever it happens, with redelivery. |
| [doTry](../components/4.22.x/eips/doTry-eip.md) | Only some steps of a route need another reaction. The error handler, and with it redelivery and `onException`, is not used for these steps. |
| [Dead Letter Channel](../components/4.22.x/eips/dead-letter-channel.md) | A message that fails in the end must be kept somewhere. |
| [Circuit Breaker](../components/4.22.x/eips/circuitBreaker-eip.md) | Another system is down, and you do not want to call it all the time. |

## Other choices

-   [Camel Main, Spring Boot or Quarkus](runtimes-and-deployment.md)
    
-   [Which AI component](../components/4.22.x/ai-llm-integration-guide.md)
    
-   [Which cluster service](clustering.md)
    
-   [Header, exchange property or variable](exchange.md)