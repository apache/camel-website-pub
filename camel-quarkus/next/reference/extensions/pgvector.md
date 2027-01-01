# PGVector

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since4.0.0 Native since4.0.0

Store, delete and search vector embeddings in a PostgreSQL table with the pgvector extension.

## What’s inside

-   [PGVector component](../../../../components/next/pgvector-component.md), URI syntax: `pgvector:collection`
    

Please refer to the above link for usage and configuration details.

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-pgvector)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-pgvector</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.

## Additional Camel Quarkus configuration

### Configuring a DataSource

This extension leverages [Quarkus Agroal](https://quarkus.io/guides/datasource) for `DataSource` support. Setting up a `DataSource` can be achieved via configuration properties.

```properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.username=your-username
quarkus.datasource.password=your-password
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/your-database
quarkus.datasource.jdbc.max-size=16
```

The Camel PGVector component will automatically resolve the `DataSource` bean from the registry.

#### Multiple DataSources

When configuring multiple datasources, give each one a name and select the one to be used on a PGVector endpoint with the `dataSource` URI option, referencing the datasource name with the `#` prefix. For example, with a named `DataSource` called `vectorDb`:

```properties
quarkus.datasource.vectorDb.db-kind=postgresql
quarkus.datasource.vectorDb.username=your-username
quarkus.datasource.vectorDb.password=your-password
quarkus.datasource.vectorDb.jdbc.url=jdbc:postgresql://localhost:5432/your-vector-database
quarkus.datasource.vectorDb.jdbc.max-size=16
```

```java
from("direct:upsert")
    .to("pgvector:embeddings?dataSource=#vectorDb&dimension=384");
```

### The `vector` database extension

The target PostgreSQL database must have the [pgvector](https://github.com/pgvector/pgvector) extension available. The component attempts to run `CREATE EXTENSION IF NOT EXISTS vector`, which requires the pgvector binaries to be installed on the PostgreSQL server (and sufficient privileges for the configured database user). Alternatively, enable it up front in your database with:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

#### Quarkus Dev Services

In dev and test mode you can take advantage of [Dev Services for Databases](https://quarkus.io/guides/databases-dev-services), so that a containerized PostgreSQL instance is started for you when no `quarkus.datasource.jdbc.url` is configured.

> **Important**
> The default PostgreSQL image used by Dev Services does **not** include the pgvector extension. Configure Dev Services to use an image that ships it, such as the [pgvector/pgvector](https://hub.docker.com/r/pgvector/pgvector) image:

```properties
quarkus.datasource.devservices.image-name=pgvector/pgvector:0.8.1-pg17
```

For a named datasource, include the datasource name in the property key:

```properties
quarkus.datasource.vectorDb.devservices.image-name=pgvector/pgvector:0.8.1-pg17
```