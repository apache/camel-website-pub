# MongoDB - Connections

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to MongoDB Component](../mongodb-component.md)

Which client an endpoint uses, one client for all endpoints, and the options of a connection.

## Which Client Is Used

Camel takes the first one of these:

1.  The client in the option `mongoConnection` of the endpoint
    
2.  A new client, when the endpoint has `hosts` or `connectionUriString`
    
3.  The only `MongoClient` of your application, or the one in the option `mongoConnection` of the component
    
4.  The bean with the name after `mongodb:`
    

An endpoint with `hosts` or `connectionUriString` has a client of its own, with its own connections. They are closed when the route is removed or your application stops. All other clients belong to your application, and Camel does not close them.

## One Client for All Endpoints

Make the client as a bean. Your application then has one pool of connections:

**Java**

```java
@BindToRegistry(value = "shop", destroyMethod = "close")
public MongoClient shop() {
    return MongoClients.create("mongodb://localhost:27017/?w=majority");
}
```

**XML**

```xml
<bean name="shop" type="com.mongodb.client.MongoClients" factoryMethod="create" destroyMethod="close">
  <constructors>
    <constructor index="0" value="mongodb://localhost:27017/?w=majority"/>
  </constructors>
</bean>
```

**YAML**

```yaml
- beans:
    - name: shop
      type: com.mongodb.client.MongoClients
      factoryMethod: create
      destroyMethod: close
      constructors:
        "0": "mongodb://localhost:27017/?w=majority"
```

Or write one line in `application.properties`:

```properties
camel.beans.shop=#class:com.mongodb.client.MongoClients#create('mongodb://localhost:27017/?w=majority')
```

### Spring Boot

With `spring-boot-starter-mongodb`, Spring Boot makes the client from `spring.mongodb.uri`. Its name is `mongo`, and all endpoints use it, as it is the only one. Before Spring Boot 4, the names were `spring.data.mongodb.*`. With more than one client, write its name after `mongodb:`.

## Options of the Connection

These options of an endpoint are for the client that it makes itself, from `hosts` or `connectionUriString`:

 
| For | Options |
| --- | --- |
| Timeouts | `connectTimeoutMS`, `socketTimeoutMS`, `serverSelectionTimeoutMS`, `waitQueueTimeoutMS`, `heartbeatFrequencyMS` |
| The pool | `minPoolSize`, `maxPoolSize`, `maxConnecting`, `maxIdleTimeMS`, `maxLifeTimeMS` |
| A replica set | `replicaSet`, `readPreference`, `readPreferenceTags`, `maxStalenessSeconds`, `localThresholdMS`, `directConnection`, `loadBalanced`, `srvServiceName`, `srvMaxHosts` |
| Trying again | `retryWrites`, `retryReads` |
| Others | `appName`, `compressors`, `zlibCompressionLevel` |
> **Warning**
> They do not change a client of your application. Camel then writes a `WARN` with the options that it does not use. For such a client, write them in its address, such as `mongodb://db1,db2,db3/?replicaSet=rs0&readPreference=nearest`.

With both `connectionUriString` and an option, the option counts when it is not at its default. `readPreference`, `readPreferenceTags` and `maxStalenessSeconds` belong together: when you set one of them, the address counts for none of the three.

> **Tip**
> By default, a read has no timeout (`socketTimeoutMS=0`). Set it, so that a route does not hang when the network is lost.

## TLS

With an address of MongoDB Atlas (`mongodb+srv://`), TLS is on already. Otherwise, set `tls=true`. When your server has a certificate of your own company, set `sslContextParameters=#mySsl`, see [JSSE Utility](../../../manual/camel-configuration-utilities.md). Use `tlsAllowInvalidHostnames=true` only for tests.

## The Client of the Kamelets

The Kamelets for MongoDB use the bean `org.apache.camel.component.mongodb.SslAwareMongoClient`. You can use it too. It has the properties `hosts`, `username`, `password`, `ssl`, `sslValidationEnabled` and `readPreference`. The user must be in the database `admin`. Write the password as it is, without encoding.