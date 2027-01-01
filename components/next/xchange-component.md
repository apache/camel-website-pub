# XChange

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The XChange component uses the [XChange](https://knowm.org/open-source/xchange/) Java library to provide access to 60+ Bitcoin and Altcoin exchanges.

Camel can get the ticker of a currency pair, the currencies and currency pairs of an exchange with their metadata, and the balances, wallets and funding history of an account. The component does not place orders and does not query historical market data.

-   **Category**: Blockchain
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.21
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/xchange.md), [Quarkus](../../camel-quarkus/next/reference/extensions/xchange.md) (JVM and native)
-   **Secrets**: [`apiKey`](#_endpoint_query_option_apiKey), [`secretKey`](#_endpoint_query_option_secretKey)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-xchange</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-xchange-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-xchange</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-xchange` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
xchange://exchange?options
```

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Usage

### Authentication

This component communicates with supported cryptocurrency exchanges via REST API. Some API requests use simple unauthenticated GET request. For most of the interesting stuff, however, you’d need an account with the exchange and have API access keys enabled.

These API access keys need to be guarded tightly, especially so when they also allow for the withdraw functionality. In which case, anyone who can get hold of your API keys can easily transfer funds from your account to some other address i.e. steal your money.

The `apiKey` and `secretKey` options set the API access keys of an endpoint, for example from property placeholders or a vault: `xchange:binance?service=account&method=balances&apiKey={{binance.apiKey}}&secretKey={{binance.secretKey}}`.

If they are not set, the XChange module of the exchange decides. Some modules read the keys from an exchange specific properties file in your SSH directory. For Binance, for example, this would be: `~/.ssh/binance-secret.keys`

```
##
# This file MUST NEVER be committed to source control.
# It is therefore added to .gitignore.
#
apiKey = GuRW0*********
secretKey = nKLki************
```

### Services and methods

Each method belongs to one service, and an endpoint with a method of another service fails when it is created:

 
| Service | Methods |
| --- | --- |
| `account` | `balances`, `fundingHistory`, `wallets` |
| `marketdata` | `ticker` |
| `metadata` | `currencies`, `currencyMetaData`, `currencyPairs`, `currencyPairMetaData` |

### Currency and currency pair

The `ticker` and `currencyPairMetaData` methods use the currency pair of the `CurrencyPair` header, else of the message body, else of the `currencyPair` option. The `currencyMetaData` method uses the currency of the `Currency` header, else of the message body, else of the `currency` option.

The header, the body and the option can be an XChange `CurrencyPair` or `Currency`, or text such as `BTC/USDT` and `BTC`. Text in the header or the body with a currency that XChange does not know fails the exchange: Camel does not register a new currency in XChange for text that comes with a message. A `currency` or `currencyPair` option with a currency that XChange does not know fails the creation of the endpoint.

### JSON data type transformer

The `xchange:application-json` data type transformer converts XChange response payloads to JSON strings. It accepts:

-   An XChange DTO body (such as a `Ticker`, `AccountInfo`, `Wallet` or currency metadata) — serializes it with Jackson.
    
-   A `List` or `Iterable` body, or a `Map` body — serializes it as a JSON array or object. Elements and values may be DTOs or plain values, mirroring the MongoDB JSON transformer.
    
-   A `String` or `byte[]` body — passes through unchanged.
    
-   Other body types pass through unchanged without a `Content-Type` header.
    

The transformer sets the `Content-Type` header to `application/json` when it converts a body.

Serialization uses Jackson with Jackson 2-compatible defaults: fields with `null` values are included, and dates appear as epoch milliseconds. For example, a `Ticker` for BTC/USDT becomes:

```json
{
  "instrument": "BTC/USDT",
  "open": null,
  "last": 100000.50,
  "bid": 99999.00,
  "ask": 100001.00,
  "high": null,
  "low": null,
  "vwap": null,
  "volume": null,
  "quoteVolume": null,
  "timestamp": 1700000000000,
  "bidSize": null,
  "askSize": null,
  "percentageChange": null
}
```

The following YAML route fetches a ticker and transforms the response to JSON:

```yaml
- route:
    from:
      uri: direct:ticker
      steps:
        - to:
            uri: xchange:binance
            parameters:
              service: marketdata
              method: ticker
              currencyPair: BTC/USDT
        - transformDataType:
            toType: xchange:application-json
        - log:
            message: "JSON result: ${body}"
```

## Examples

In this sample we find the current Bitcoin market price in USDT:

**Java**

```java
from("direct:ticker").to("xchange:binance?service=marketdata&method=ticker&currencyPair=BTC/USDT");
```

**XML**

```xml
<route>
  <from uri="direct:ticker"/>
  <to uri="xchange:binance?service=marketdata&amp;method=ticker&amp;currencyPair=BTC/USDT"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:ticker
      steps:
        - to:
            uri: xchange:binance
            parameters:
              service: marketdata
              method: ticker
              currencyPair: BTC/USDT
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The XChange endpoint is configured using URI syntax:

```
xchange:name
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (producer) | **Required** The name of the exchange in XChange, for example binance, for which the component loads the class org.knowm.xchange.binance.BinanceExchange. The XChange module of the exchange must be on the classpath, and camel-xchange includes only the one of Binance. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **currency** (producer) | The currency, such as BTC, for the currencyMetaData method when neither the Currency header nor the message body gives one. A currency that XChange does not know fails the creation of the endpoint. |  | Currency |
| **currencyPair** (producer) | The currency pair, such as BTC/USDT, for the ticker and currencyPairMetaData methods when neither the CurrencyPair header nor the message body gives one. A currency that XChange does not know fails the creation of the endpoint. |  | String |
| **method** (producer) | 
**Required** The method to call, and its result is the message body. The account service has balances, fundingHistory and wallets, the marketdata service has ticker, and the metadata service has currencies, currencyMetaData, currencyPairs and currencyPairMetaData.

Enum values:

-   balances
    
-   fundingHistory
    
-   wallets
    
-   currencies
    
-   currencyMetaData
    
-   currencyPairs
    
-   currencyPairMetaData
    
-   ticker
    





 |  | XChangeMethod |
| **service** (producer) | 

**Required** The XChange service that the method belongs to. Creating the endpoint fails if the method belongs to another service.

Enum values:

-   marketdata
    
-   metadata
    
-   account
    





 |  | XChangeService |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **apiKey** (security) | The API key of the account at the exchange, for the account service. If not set, the exchange module of XChange decides, for example the one of Binance reads it from the file binance-secret.keys. |  | String |
| **secretKey** (security) | The secret key of the account at the exchange, for the account service. If not set, the exchange module of XChange decides, for example the one of Binance reads it from the file binance-secret.keys. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.xchange.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The XChange component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **Currency** (producer) Constant: [`HEADER_CURRENCY`](https://javadoc.io/doc/org.apache.camel/camel-xchange/latest/org/apache/camel/component/xchange/XChangeConfiguration.html#HEADER_CURRENCY) | The currency for the currencyMetaData method, as an XChange Currency or as text such as BTC. It replaces the message body and the currency option. Text with a currency that XChange does not know fails the exchange. |  | Currency |
| **CurrencyPair** (producer) Constant: [`HEADER_CURRENCY_PAIR`](https://javadoc.io/doc/org.apache.camel/camel-xchange/latest/org/apache/camel/component/xchange/XChangeConfiguration.html#HEADER_CURRENCY_PAIR) | The currency pair for the ticker and currencyPairMetaData methods, as an XChange CurrencyPair or as text such as BTC/USDT. It replaces the message body and the currencyPair option. Text with a currency that XChange does not know fails the exchange. |  | CurrencyPair |

## Message Body

The message body at each side of the XChange component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | Read only by ticker and currencyPairMetaData, as a CurrencyPair, and by currencyMetaData, as a Currency, when the CurrencyPair or Currency header is not set. Text such as BTC/USDT or BTC is converted; a currency XChange does not know fails. |
| **Producer output** | `pojo`, `list` or `null` | 
The XChange object of the method: a Ticker, a List of Currency, CurrencyPair, Balance, Wallet or FundingRecord, or the CurrencyMetaData or InstrumentMetaData, null for one the exchange does not know.

-   With `method=ticker`: `pojo` (`org.knowm.xchange.dto.marketdata.Ticker`)
    
-   With `method=currencies`: `list` (`java.util.List<org.knowm.xchange.currency.Currency>`)
    
-   With `method=currencyPairs`: `list` (`java.util.List<org.knowm.xchange.currency.CurrencyPair>`)
    
-   With `method=currencyMetaData`: `pojo` or `null`
    
-   With `method=currencyPairMetaData`: `pojo` or `null`
    
-   With `method=balances`: `list` (`java.util.List<org.knowm.xchange.dto.account.Balance>`)
    
-   With `method=wallets`: `list` (`java.util.List<org.knowm.xchange.dto.account.Wallet>`)
    
-   With `method=fundingHistory`: `list` (`java.util.List<org.knowm.xchange.dto.account.FundingRecord>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).