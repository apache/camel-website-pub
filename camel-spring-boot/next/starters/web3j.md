# Web3j Ethereum Blockchain

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Call the JSON-RPC API of an Ethereum node with web3j, and receive new blocks, transactions and logs from it.

## What’s inside

-   [Web3j Ethereum Blockchain component](../../../components/next/web3j-component.md), URI syntax: `web3j:nodeAddress`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-web3j-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 39 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.web3j.address | The address of the account or contract, for ETH\_GET\_BALANCE, ETH\_GET\_STORAGE\_AT, ETH\_GET\_TRANSACTION\_COUNT, ETH\_GET\_CODE and ETH\_SIGN, or the Whisper identity for SHH\_HAS\_IDENTITY and SHH\_ADD\_TO\_GROUP. |  | String |
| camel.component.web3j.addresses | A comma separated list of the contract addresses whose logs the ETH\_LOG\_OBSERVABLE consumer receives, and that the ETH\_NEW\_FILTER and ETH\_GET\_LOGS operations of the producer filter on. |  | String |
| camel.component.web3j.at-block | The block that the operation reads the state at: a block number in decimal or in hex with the 0x prefix, or a block tag: earliest, latest, pending, safe, finalized or accepted. Used by ETH\_GET\_BALANCE, ETH\_GET\_STORAGE\_AT, ETH\_GET\_TRANSACTION\_COUNT, ETH\_GET\_CODE, ETH\_CALL, ETH\_GET\_BLOCK\_BY\_NUMBER, ETH\_GET\_BLOCK\_TRANSACTION\_COUNT\_BY\_NUMBER, ETH\_GET\_UNCLE\_COUNT\_BY\_BLOCK\_NUMBER, ETH\_GET\_TRANSACTION\_BY\_BLOCK\_NUMBER\_AND\_INDEX and ETH\_GET\_UNCLE\_BY\_BLOCK\_NUMBER\_AND\_INDEX. | latest | String |
| camel.component.web3j.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.web3j.block-hash | The hash of the block, for ETH\_GET\_BLOCK\_BY\_HASH, ETH\_GET\_BLOCK\_TRANSACTION\_COUNT\_BY\_HASH, ETH\_GET\_UNCLE\_COUNT\_BY\_BLOCK\_HASH, ETH\_GET\_TRANSACTION\_BY\_BLOCK\_HASH\_AND\_INDEX and ETH\_GET\_UNCLE\_BY\_BLOCK\_HASH\_AND\_INDEX. |  | String |
| camel.component.web3j.bridge-error-handler | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | Boolean |
| camel.component.web3j.client-id | A random id of 32 bytes, as a hex string, that identifies the client in ETH\_SUBMIT\_HASHRATE. |  | String |
| camel.component.web3j.configuration | The configuration that the endpoints of this component start from. Each endpoint uses a copy, and the options set on the endpoint override it. The option is a org.apache.camel.component.web3j.Web3jConfiguration type. |  | Web3jConfiguration |
| camel.component.web3j.data | The data, as a hex string. For ETH\_SEND\_TRANSACTION, ETH\_CALL, ETH\_ESTIMATE\_GAS and QUORUM\_ETH\_SEND\_TRANSACTION, the data of the transaction: the compiled code of a contract to create, or the hash of the method signature and the encoded parameters of a contract call. For SHH\_POST, the payload of the Whisper message. SHH\_NEW\_FILTER reads it as the Whisper identity when toAddress is not set, for compatibility. |  | String |
| camel.component.web3j.database-name | The name of the local database of the node, for the DB\_PUT\_STRING, DB\_GET\_STRING, DB\_PUT\_HEX and DB\_GET\_HEX operations. |  | String |
| camel.component.web3j.enabled | Whether to enable auto configuration of the web3j component. This is enabled by default. |  | Boolean |
| camel.component.web3j.filter-id | The id of the filter, as a decimal number, for ETH\_UNINSTALL\_FILTER, ETH\_GET\_FILTER\_CHANGES, ETH\_GET\_FILTER\_LOGS, SHH\_UNINSTALL\_FILTER, SHH\_GET\_FILTER\_CHANGES and SHH\_GET\_MESSAGES. The option is a java.math.BigInteger type. |  | BigInteger |
| camel.component.web3j.from-address | The address that the transaction is sent from, for ETH\_SEND\_TRANSACTION, ETH\_CALL, ETH\_ESTIMATE\_GAS and QUORUM\_ETH\_SEND\_TRANSACTION, or the Whisper identity of the sender for SHH\_POST. |  | String |
| camel.component.web3j.from-block | The first block of the range: a block number in decimal or in hex with the 0x prefix, or a block tag: earliest, latest, pending, safe, finalized or accepted. Used by the ETH\_NEW\_FILTER and ETH\_GET\_LOGS operations of the producer, and the ETH\_LOG\_OBSERVABLE, REPLAY\_BLOCKS\_OBSERVABLE and REPLAY\_TRANSACTIONS\_OBSERVABLE operations of the consumer. | latest | String |
| camel.component.web3j.full-transaction-objects | Whether a block holds the full transaction objects (true) or only the hashes of its transactions (false). For ETH\_GET\_BLOCK\_BY\_HASH and ETH\_GET\_BLOCK\_BY\_NUMBER, and the BLOCK\_OBSERVABLE and REPLAY\_BLOCKS\_OBSERVABLE operations of the consumer. | false | Boolean |
| camel.component.web3j.gas-limit | The maximum amount of gas that the transaction can use, for ETH\_SEND\_TRANSACTION, ETH\_CALL and QUORUM\_ETH\_SEND\_TRANSACTION. When not set, the node chooses it. The option is a java.math.BigInteger type. |  | BigInteger |
| camel.component.web3j.gas-price | The price in wei of each unit of gas, for ETH\_SEND\_TRANSACTION and ETH\_CALL. When not set, the node chooses it. The option is a java.math.BigInteger type. |  | BigInteger |
| camel.component.web3j.hashrate | The hash rate that ETH\_SUBMIT\_HASHRATE reports, as a hex string of 32 bytes. |  | String |
| camel.component.web3j.header-pow-hash | The proof-of-work hash of the block header (256 bits), as a hex string, for ETH\_SUBMIT\_WORK. |  | String |
| camel.component.web3j.index | The index of the transaction or the uncle in the block, as a decimal number, for ETH\_GET\_TRANSACTION\_BY\_BLOCK\_HASH\_AND\_INDEX, ETH\_GET\_TRANSACTION\_BY\_BLOCK\_NUMBER\_AND\_INDEX, ETH\_GET\_UNCLE\_BY\_BLOCK\_HASH\_AND\_INDEX and ETH\_GET\_UNCLE\_BY\_BLOCK\_NUMBER\_AND\_INDEX. The option is a java.math.BigInteger type. |  | BigInteger |
| camel.component.web3j.key-name | The key in the local database of the node, for the DB\_PUT\_STRING, DB\_GET\_STRING, DB\_PUT\_HEX and DB\_GET\_HEX operations. |  | String |
| camel.component.web3j.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |
| camel.component.web3j.mix-digest | The mix digest (256 bits), as a hex string, for ETH\_SUBMIT\_WORK. |  | String |
| camel.component.web3j.nonce | The nonce. For ETH\_SEND\_TRANSACTION, ETH\_CALL and QUORUM\_ETH\_SEND\_TRANSACTION, the nonce of the transaction in decimal or in hex with the 0x prefix; when not set, the node chooses it. For ETH\_SUBMIT\_WORK, the proof-of-work nonce found (64 bits), as a hex string. |  | String |
| camel.component.web3j.operation | Operation to use. The producer needs an operation, set with this option or the CamelWeb3jOperation header. The consumer needs one of the observable operations: ETH\_LOG\_OBSERVABLE, ETH\_BLOCK\_HASH\_OBSERVABLE, ETH\_PENDING\_TRANSACTION\_HASH\_OBSERVABLE, TRANSACTION\_OBSERVABLE, PENDING\_TRANSACTION\_OBSERVABLE, BLOCK\_OBSERVABLE, REPLAY\_BLOCKS\_OBSERVABLE or REPLAY\_TRANSACTIONS\_OBSERVABLE. | transaction | String |
| camel.component.web3j.position | The position (slot) in the storage of the contract that ETH\_GET\_STORAGE\_AT reads, as a decimal number. The option is a java.math.BigInteger type. |  | BigInteger |
| camel.component.web3j.priority | The priority of the Whisper message that SHH\_POST sends. The option is a java.math.BigInteger type. |  | BigInteger |
| camel.component.web3j.private-for | A comma separated list of the public keys of the Quorum nodes that receive the private transaction that QUORUM\_ETH\_SEND\_TRANSACTION sends. |  | String |
| camel.component.web3j.quorum-a-p-i | Whether the endpoint builds a Quorum client instead of a Web3j client. The QUORUM\_ETH\_SEND\_TRANSACTION, QUORUM\_NODE\_INFO and QUORUM\_GET\_PRIVATE\_PAYLOAD operations need it. Not used when the web3j option is set. | false | Boolean |
| camel.component.web3j.sha3-hash-of-data-to-sign | The data that ETH\_SIGN signs, as a hex string. The node signs it, with the Ethereum signed message prefix, with the key of the account in the address option. |  | String |
| camel.component.web3j.signed-transaction-data | The signed transaction that ETH\_SEND\_RAW\_TRANSACTION sends, RLP encoded as a hex string: a message call or a contract creation. |  | String |
| camel.component.web3j.source-code | The source code that ETH\_COMPILE\_LLL, ETH\_COMPILE\_SOLIDITY or ETH\_COMPILE\_SERPENT compiles. |  | String |
| camel.component.web3j.to-address | The address that the transaction is sent to, for ETH\_SEND\_TRANSACTION, ETH\_CALL, ETH\_ESTIMATE\_GAS and QUORUM\_ETH\_SEND\_TRANSACTION (not set for a contract creation), or the Whisper identity of the receiver for SHH\_POST and SHH\_NEW\_FILTER. |  | String |
| camel.component.web3j.to-block | The last block of the range: a block number in decimal or in hex with the 0x prefix, or a block tag: earliest, latest, pending, safe, finalized or accepted. Used by the ETH\_NEW\_FILTER and ETH\_GET\_LOGS operations of the producer, and the ETH\_LOG\_OBSERVABLE, REPLAY\_BLOCKS\_OBSERVABLE and REPLAY\_TRANSACTIONS\_OBSERVABLE operations of the consumer. | latest | String |
| camel.component.web3j.topics | A comma separated list of the log topics that the ETH\_LOG\_OBSERVABLE consumer filters on, matched by position: the first entry matches the first topic of a log, and so on, and an empty entry matches any topic at its position. Also the topics of the ETH\_NEW\_FILTER, ETH\_GET\_LOGS and SHH\_NEW\_FILTER operations of the producer, and the topics of the Whisper message that SHH\_POST sends. |  | String |
| camel.component.web3j.transaction-hash | The hash of the transaction, for ETH\_GET\_TRANSACTION\_BY\_HASH and ETH\_GET\_TRANSACTION\_RECEIPT. |  | String |
| camel.component.web3j.ttl | The time to live in seconds of the Whisper message that SHH\_POST sends. The option is a java.math.BigInteger type. |  | BigInteger |
| camel.component.web3j.value | The amount of wei that the transaction transfers, for ETH\_SEND\_TRANSACTION, ETH\_CALL and QUORUM\_ETH\_SEND\_TRANSACTION. The option is a java.math.BigInteger type. |  | BigInteger |
| camel.component.web3j.web3j | The Web3j client to use, instead of the one that the endpoint builds from the node address. When set, the node address and the quorumAPI option are not used: set a Quorum client for the QUORUM\_ETH\_SEND\_TRANSACTION, QUORUM\_NODE\_INFO and QUORUM\_GET\_PRIVATE\_PAYLOAD operations. The option is a org.web3j.protocol.Web3j type. |  | Web3j |