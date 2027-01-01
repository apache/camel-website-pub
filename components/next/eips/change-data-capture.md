# Change Data Capture

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel supports the [Change Data Capture](https://en.wikipedia.org/wiki/Change_data_capture) pattern.

This pattern allows tracking changes in databases, and then let applications listen to change events, and react accordingly. For example, this can be used as a [Messaging Bridge](messaging-concepts.md#_messaging_bridge) to bridge two systems.

![Debezium connectors in Kafka Connect read the changes of a MySQL and a Postgres database into Apache Kafka, from where another connector writes them to Elasticsearch](_images/eip/CDC-Debezium.png)

Camel integrates with [Debezium](https://debezium.io/), which is a CDC system. There are a number of Camel Debezium components that work with different databases such as MySQL, Postgres, and MongoDB.

## Example

The [Debezium example](https://github.com/apache/camel-examples/tree/main/debezium-eventhubs-blob) reads the changes of a MySQL database, and sends them through Azure Event Hubs to Azure Blob Storage.