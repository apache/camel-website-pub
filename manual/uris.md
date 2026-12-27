# URIs

Camel makes extensive use of URIs to allow you to refer to [Endpoints](endpoint.md).

For example, consider the following URI:

```text
kafka:cheese?brokers=mykafka:1234&clientId=foo
```

This endpoint is created by the [Kafka](../components/4.22.x/kafka-component.md) component. The URI has three parts:

  
| Part | In the example | Meaning |
| --- | --- | --- |
| Scheme | `kafka` | The name of the component that creates the endpoint. |
| Context path | `cheese` | The path options of the endpoint; here the Kafka topic to use. |
| Query parameters | `brokers=mykafka:1234&clientId=foo` | The other options of the endpoint: the remote Kafka broker to connect to, and the client id. |

The options of each endpoint are listed on the page of its component.

> **Tip**
> In the YAML DSL (with `parameters`) and with the [Endpoint DSL](Endpoint-dsl.md) in Java, the options can also be written one by one instead of in one long URI. A value with special characters, such as a password, goes in `RAW(…​)`, see [Endpoints](endpoint.html#_configuring_parameter_values_using_raw_values_such_as_passwords).

## More Information

See also [Endpoints](endpoint.md)