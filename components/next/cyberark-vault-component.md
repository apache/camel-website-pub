# CyberArk Vault

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The CyberArk Vault component supports [CyberArk Conjur](https://www.cyberark.com/products/conjur/) Vault service.

Prerequisites

You must have access to a CyberArk Conjur instance and have the necessary credentials (username/password, API key, or auth token) to access it.

-   **Category**: Cloud, Security
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/cyberark-vault.md), [Quarkus](../../camel-quarkus/next/reference/extensions/cyberark-vault.md) (JVM and native)
-   **Secrets**: [`apiKey`](#_endpoint_query_option_apiKey), [`authToken`](#_endpoint_query_option_authToken), [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run cyberark conjur` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-cyberark-vault</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-cyberark-vault-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-cyberark-vault</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-cyberark-vault` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

```
cyberark-vault:label[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (13) | [Component Options](#_generated_component) (14) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

Where `label` is the default ID of the secret, which is the ID of a Conjur variable, for example `db/password`.

The `secretId` option of the endpoint replaces the ID given by `label`, and the `CamelCyberArkVaultSecretId` message header replaces both.

### Authentication Methods

The component supports multiple authentication methods with CyberArk Conjur:

1.  **Username/Password Authentication**: Use username and password to authenticate
    
2.  **API Key Authentication**: Use username and API key (recommended for programmatic access)
    
3.  **Pre-authenticated Token**: Use a pre-obtained authentication token
    

The endpoint fails to start when it has no usable credentials (an `authToken`, or a `username` with an `apiKey` or a `password`) and no `conjurClient` is set.

When Conjur rejects the access token with HTTP 401, for example because it has expired, the component authenticates again with the API key or the password, and retries the call once. A pre-authenticated token cannot be renewed: the call fails with the 401 response, and a new token has to be configured. The `authToken` takes precedence: when it is set, the component uses only that token, also when a `username` with an `apiKey` or a `password` is set as well.

### Using CyberArk Conjur Vault Property Function

To use this function, you’ll need to provide credentials to CyberArk Conjur Service as environment variables:

```bash
export CAMEL_VAULT_CYBERARK_URL=https://conjur.example.com
export CAMEL_VAULT_CYBERARK_ACCOUNT=myaccount
export CAMEL_VAULT_CYBERARK_USERNAME=admin
export CAMEL_VAULT_CYBERARK_PASSWORD=secretpassword
```

You can also configure the credentials in the `application.properties` file such as:

```properties
camel.vault.cyberark.url=https://conjur.example.com
camel.vault.cyberark.account=myaccount
camel.vault.cyberark.username=admin
camel.vault.cyberark.password=secretpassword
```

> **Note**
> If you’re running the application on a Kubernetes based cloud platform, you can initialize the environment variables from a Secret or ConfigMap to enhance security.

For API key authentication:

```bash
export CAMEL_VAULT_CYBERARK_URL=https://conjur.example.com
export CAMEL_VAULT_CYBERARK_ACCOUNT=myaccount
export CAMEL_VAULT_CYBERARK_USERNAME=host/myapp
export CAMEL_VAULT_CYBERARK_API_KEY=3ahx8dy3...
```

Or in `application.properties`:

```properties
camel.vault.cyberark.url=https://conjur.example.com
camel.vault.cyberark.account=myaccount
camel.vault.cyberark.username=host/myapp
camel.vault.cyberark.apiKey=3ahx8dy3...
```

### Operations

The component supports the following operations:

-   **getSecret** (default) - Retrieve a secret value from CyberArk Conjur
    
-   **createSecret** - Create or update a secret in CyberArk Conjur
    

You can specify the operation either as a URI parameter or via a message header (`CamelCyberArkVaultOperation`).

### Examples

#### Property Placeholders

At this point, you can access secrets using property placeholders in your routes:

**Java**

```java
from("direct:start")
    .setHeader("DatabasePassword", simple("{{cyberark:db/password}}"))
    .to("direct:next");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="DatabasePassword">
    <simple>{{cyberark:db/password}}</simple>
  </setHeader>
  <to uri="direct:next"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: DatabasePassword
            expression:
              simple:
                expression: "{{cyberark:db/password}}"
        - to:
            uri: direct:next
```

You can also specify a default value in case the secret doesn’t exist:

**Java**

```java
from("direct:start")
    .setHeader("Password", simple("{{cyberark:db/password:defaultPassword}}"))
    .to("direct:next");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="Password">
    <simple>{{cyberark:db/password:defaultPassword}}</simple>
  </setHeader>
  <to uri="direct:next"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: Password
            expression:
              simple:
                expression: "{{cyberark:db/password:defaultPassword}}"
        - to:
            uri: direct:next
```

#### Retrieve JSON Field from Secret

If your secret contains JSON data, you can extract specific fields:

**Java**

```java
from("direct:start")
    .setHeader("Username", simple("{{cyberark:database#username}}"))
    .setHeader("Password", simple("{{cyberark:database#password}}"))
    .to("direct:next");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="Username">
    <simple>{{cyberark:database#username}}</simple>
  </setHeader>
  <setHeader name="Password">
    <simple>{{cyberark:database#password}}</simple>
  </setHeader>
  <to uri="direct:next"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: Username
            expression:
              simple:
                expression: "{{cyberark:database#username}}"
        - setHeader:
            name: Password
            expression:
              simple:
                expression: "{{cyberark:database#password}}"
        - to:
            uri: direct:next
```

#### Retrieve a Secret (getSecret)

You can retrieve a secret using the component endpoint:

Using URI parameter:

**Java**

```java
from("direct:start")
    .to("cyberark-vault:secret?operation=getSecret&secretId=db/password&url=https://conjur.example.com&account=myaccount&username=admin&password=secretpass")
    .log("Retrieved secret: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="cyberark-vault:secret?operation=getSecret&amp;secretId=db/password&amp;url=https://conjur.example.com&amp;account=myaccount&amp;username=admin&amp;password=secretpass"/>
  <log message="Retrieved secret: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: cyberark-vault:secret
            parameters:
              operation: getSecret
              secretId: db/password
              url: "https://conjur.example.com"
              account: myaccount
              username: admin
              password: secretpass
        - log:
            message: "Retrieved secret: ${body}"
```

Using message header for dynamic secret retrieval:

**Java**

```java
from("direct:start")
    .setHeader("CamelCyberArkVaultSecretId", simple("${header.secretName}"))
    .to("cyberark-vault:secret?operation=getSecret&url=https://conjur.example.com&account=myaccount&username=admin&password=secretpass")
    .log("Retrieved secret: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelCyberArkVaultSecretId">
    <simple>${header.secretName}</simple>
  </setHeader>
  <to uri="cyberark-vault:secret?operation=getSecret&amp;url=https://conjur.example.com&amp;account=myaccount&amp;username=admin&amp;password=secretpass"/>
  <log message="Retrieved secret: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelCyberArkVaultSecretId
            expression:
              simple:
                expression: "${header.secretName}"
        - to:
            uri: cyberark-vault:secret
            parameters:
              operation: getSecret
              url: "https://conjur.example.com"
              account: myaccount
              username: admin
              password: secretpass
        - log:
            message: "Retrieved secret: ${body}"
```

> **Note**
> When the secret ID comes from a message header, whoever sends the message chooses which secret is read. Check the value in the route before the `cyberark-vault` endpoint, or map it from a fixed set of secret IDs.

Retrieve a specific version of a secret:

**Java**

```java
from("direct:start")
    .setHeader("CamelCyberArkVaultSecretVersion", constant("3"))
    .to("cyberark-vault:secret?secretId=db/password&url=https://conjur.example.com&account=myaccount&username=admin&apiKey=3ahx8dy3...")
    .log("Retrieved secret version 3: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelCyberArkVaultSecretVersion">
    <constant>3</constant>
  </setHeader>
  <to uri="cyberark-vault:secret?secretId=db/password&amp;url=https://conjur.example.com&amp;account=myaccount&amp;username=admin&amp;apiKey=3ahx8dy3..."/>
  <log message="Retrieved secret version 3: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelCyberArkVaultSecretVersion
            expression:
              constant:
                expression: "3"
        - to:
            uri: cyberark-vault:secret
            parameters:
              secretId: db/password
              url: "https://conjur.example.com"
              account: myaccount
              username: admin
              apiKey: "3ahx8dy3..."
        - log:
            message: "Retrieved secret version 3: ${body}"
```

#### Create or Update a Secret (createSecret)

To create or update a secret, use the createSecret operation with the secret value in the message body or header:

Using message body:

**Java**

```java
from("direct:start")
    .setBody(constant("mySecretValue123"))
    .to("cyberark-vault:secret?operation=createSecret&secretId=app/apikey&url=https://conjur.example.com&account=myaccount&username=admin&apiKey=3ahx8dy3...")
    .log("Secret created/updated");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setBody>
    <constant>mySecretValue123</constant>
  </setBody>
  <to uri="cyberark-vault:secret?operation=createSecret&amp;secretId=app/apikey&amp;url=https://conjur.example.com&amp;account=myaccount&amp;username=admin&amp;apiKey=3ahx8dy3..."/>
  <log message="Secret created/updated"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setBody:
            expression:
              constant:
                expression: mySecretValue123
        - to:
            uri: cyberark-vault:secret
            parameters:
              operation: createSecret
              secretId: app/apikey
              url: "https://conjur.example.com"
              account: myaccount
              username: admin
              apiKey: "3ahx8dy3..."
        - log:
            message: "Secret created/updated"
```

Using message header:

**Java**

```java
from("direct:start")
    .setHeader("CamelCyberArkVaultSecretValue", constant("myNewPassword"))
    .setHeader("CamelCyberArkVaultSecretId", constant("db/password"))
    .to("cyberark-vault:secret?operation=createSecret&url=https://conjur.example.com&account=myaccount&username=admin&apiKey=3ahx8dy3...")
    .log("Secret created/updated");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelCyberArkVaultSecretValue">
    <constant>myNewPassword</constant>
  </setHeader>
  <setHeader name="CamelCyberArkVaultSecretId">
    <constant>db/password</constant>
  </setHeader>
  <to uri="cyberark-vault:secret?operation=createSecret&amp;url=https://conjur.example.com&amp;account=myaccount&amp;username=admin&amp;apiKey=3ahx8dy3..."/>
  <log message="Secret created/updated"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelCyberArkVaultSecretValue
            expression:
              constant:
                expression: myNewPassword
        - setHeader:
            name: CamelCyberArkVaultSecretId
            expression:
              constant:
                expression: db/password
        - to:
            uri: cyberark-vault:secret
            parameters:
              operation: createSecret
              url: "https://conjur.example.com"
              account: myaccount
              username: admin
              apiKey: "3ahx8dy3..."
        - log:
            message: "Secret created/updated"
```

Dynamic secret creation:

**Java**

```java
from("direct:start")
    .setBody(simple("${header.newSecretValue}"))
    .setHeader("CamelCyberArkVaultSecretId", simple("${header.secretPath}"))
    .to("cyberark-vault:secret?operation=createSecret&url=https://conjur.example.com&account=myaccount&username=admin&apiKey=3ahx8dy3...")
    .log("Secret ${header.secretPath} created/updated");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setBody>
    <simple>${header.newSecretValue}</simple>
  </setBody>
  <setHeader name="CamelCyberArkVaultSecretId">
    <simple>${header.secretPath}</simple>
  </setHeader>
  <to uri="cyberark-vault:secret?operation=createSecret&amp;url=https://conjur.example.com&amp;account=myaccount&amp;username=admin&amp;apiKey=3ahx8dy3..."/>
  <log message="Secret ${header.secretPath} created/updated"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setBody:
            expression:
              simple:
                expression: "${header.newSecretValue}"
        - setHeader:
            name: CamelCyberArkVaultSecretId
            expression:
              simple:
                expression: "${header.secretPath}"
        - to:
            uri: cyberark-vault:secret
            parameters:
              operation: createSecret
              url: "https://conjur.example.com"
              account: myaccount
              username: admin
              apiKey: "3ahx8dy3..."
        - log:
            message: "Secret ${header.secretPath} created/updated"
```

> **Note**
> When the secret ID comes from a message header, whoever sends the message chooses which secret is written. Check the value in the route before the `cyberark-vault` endpoint, or map it from a fixed set of secret IDs.

### SSL Certificate Verification

By default, the certificate and the host name of the CyberArk Conjur server are verified with the default trust store of the JVM.

When the server has a certificate of a private CA, or a self-signed certificate, provide the path of a file with that certificate, in PEM or DER format. The certificates in the file are trusted instead of the default trust store of the JVM:

```properties
camel.vault.cyberark.certificatePath=/path/to/cert.pem
```

The file can also be a resource with the `classpath:` or `file:` prefix, for example a certificate packaged with the application:

```properties
camel.vault.cyberark.certificatePath=classpath:conjur-ca.pem
```

Other prefixes, such as `http:`, are not supported, as the certificates to trust should not come from the network.

You can disable the verification for testing purposes, which trusts any server (not recommended for production):

```properties
camel.vault.cyberark.verifySsl=false
```

The `camel.vault.cyberark` properties configure the CyberArk Conjur Vault Property Function. An endpoint uses its own `certificatePath` and `verifySsl` options, which do not apply when the endpoint has a `conjurClient`. The security policy (for example `camel.main.profile=prod`) reports `verifySsl` set to `false` as an insecure SSL setting.

### Setting Up CyberArk Conjur for Testing

Before you can use the component or run integration tests, you need to set up a CyberArk Conjur instance and configure policies to define which secrets (variables) are available.

#### Step 1: Start Conjur with Docker

The easiest way to get started is using the official [Conjur Quickstart](https://github.com/cyberark/conjur-quickstart):

```bash
# Clone the quickstart repository
git clone https://github.com/cyberark/conjur-quickstart.git
cd conjur-quickstart

# Generate the master key
docker compose run --no-deps --rm conjur data-key generate > data_key

# Load master key as an environment variable
export CONJUR_DATA_KEY="$(< data_key)"

# Start Conjur and database
docker-compose up -d

# Create an admin account (in another terminal)
docker compose exec conjur conjurctl account create myConjurAccount > admin_data

# The admin API key will be in the admin_data file
cat admin_data | grep "API key"
```

Default connection details: - **URL**: `[http://localhost:8080](http://localhost:8080)` - **Account**: `myConjurAccount` - **Username**: `admin` - **API Key**: See admin\_data

#### Step 2: Load Conjur Policy

CyberArk Conjur requires you to define variables in a **policy file** before you can set their values. Here’s how to create and load a policy:

**Automated Script:**

You can also use this automated script to load the policy:

```bash
#!/bin/bash

# Replace with your actual API key from the Conjur logs
API_KEY="your-api-key-here"

# Create policy file
cat > test-secrets.yaml <<'EOF'
- !variable database
- !variable simple-secret
- !variable app/config
- !variable test/secret
- !variable production/database
- !variable api/credentials
- !variable db/primary
- !variable db/replica
- !variable cache/redis
EOF

# Copy to client container
echo "Copying policy to conjur_client..."
docker cp test-secrets.yaml conjur_client:/tmp/test-secrets.yaml

# Initialize Conjur CLI
echo "Initializing Conjur CLI..."
docker exec conjur_client conjur init -u http://conjur_server -a myConjurAccount --force

# Login
echo "Logging in..."
echo "$API_KEY" | docker exec -i conjur_client conjur login -i admin

# Load policy
echo "Loading policy..."
docker exec conjur_client conjur policy load -b root -f /tmp/test-secrets.yaml

if [ $? -eq 0 ]; then
    echo "✅ Policy loaded successfully!"
else
    echo "❌ Policy load failed"
    exit 1
fi

# Clean up
rm test-secrets.yaml
```

Save as `load-policy.sh`, make it executable (`chmod +x load-policy.sh`), update the API\_KEY, and run it.

### Running Integration Tests

The component includes integration tests that require a running CyberArk Conjur instance. The tests are **disabled by default** and only run when specific system properties are provided.

#### Prerequisites

1.  A running CyberArk Conjur instance (see "Setting Up CyberArk Conjur for Testing" above)
    
2.  Conjur policies loaded with the required variables (see Step 2 above)
    
3.  Valid Conjur credentials (URL, account, username, API key)
    

#### Required System Properties

The integration tests require these system properties:

-   `camel.cyberark.url` - CyberArk Conjur URL (e.g., `[http://localhost:8080](http://localhost:8080)`)
    
-   `camel.cyberark.account` - Conjur account name (e.g., `myConjurAccount`)
    
-   `camel.cyberark.username` - Admin username (e.g., `admin`)
    
-   `camel.cyberark.apiKey` - Admin API key
    

#### Running All Integration Tests

```bash
cd components/camel-cyberark-vault

mvn clean verify \
  -Dcamel.cyberark.url=http://localhost:8080 \
  -Dcamel.cyberark.account=myConjurAccount \
  -Dcamel.cyberark.username=admin \
  -Dcamel.cyberark.apiKey=YOUR_API_KEY_HERE
```

Replace `YOUR_API_KEY_HERE` with the actual API key from your Conjur instance.

#### Running Specific Test Classes

```bash
# Run properties function tests
mvn clean verify -Dit.test=CyberArkVaultPropertiesSourceIT \
  -Dcamel.cyberark.url=http://localhost:8080 \
  -Dcamel.cyberark.account=myConjurAccount \
  -Dcamel.cyberark.username=admin \
  -Dcamel.cyberark.apiKey=YOUR_API_KEY_HERE

# Run producer endpoint tests
mvn clean verify -Dit.test=CyberArkVaultProducerIT \
  -Dcamel.cyberark.url=http://localhost:8080 \
  -Dcamel.cyberark.account=myConjurAccount \
  -Dcamel.cyberark.username=admin \
  -Dcamel.cyberark.apiKey=YOUR_API_KEY_HERE
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The CyberArk Vault endpoint is configured using URI syntax:

```
cyberark-vault:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** The default ID of the secret, which is the ID of a Conjur variable, for example db/password. The producer uses it when the secretId option is not set, and the CamelCyberArkVaultSecretId header replaces both. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **account** (producer) | **Required** The Conjur organization account, which is part of the path of every request to the Conjur REST API. Not used when the conjurClient option is set. |  | String |
| **operation** (producer) | 
The operation that the producer performs. getSecret reads the value of the secret into the message body. createSecret stores the message body, or the CamelCyberArkVaultSecretValue header, as a new value of a variable that is declared in Conjur policy. The CamelCyberArkVaultOperation header replaces this option.

Enum values:

-   getSecret
    
-   createSecret
    





 | getSecret | CyberArkVaultOperations |
| **secretId** (producer) | The ID of the secret, which is the ID of a Conjur variable, for example db/password. If not set on the endpoint, the value of the URI path is used. The CamelCyberArkVaultSecretId header replaces this option. |  | String |
| **url** (producer) | **Required** The base URL of the Conjur server, for example [https://conjur.example.com](https://conjur.example.com). The component appends the paths of the Conjur REST API, such as /authn and /secrets, to it. Not used when the conjurClient option is set. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **conjurClient** (advanced) | To use a custom ConjurClient, for example #myClient from the registry. When set, the url, account, credential and SSL options are not used, and the endpoint does not close the client. |  | ConjurClient |
| **apiKey** (security) | The API key of the Conjur user or host given by the username option. The component exchanges it for an access token, and again when Conjur rejects the token. Used when the authToken option is not set. |  | String |
| **authToken** (security) | A Conjur access token, as returned by the Conjur authenticate request, which the component sends Base64-encoded in the Authorization header. It takes precedence over apiKey and password. The component cannot renew it, so the requests fail once the token has expired. |  | String |
| **certificatePath** (security) | Path of a file with the SSL certificate to trust when connecting to CyberArk Conjur, for example the certificate of a private CA, in PEM or DER format. The certificates in the file are trusted instead of the default trust store of the JVM. A path of the file system, or a resource with the file: or classpath: prefix, for example classpath:conjur-ca.pem. Other prefixes, such as http:, are not supported. Not used when verifySsl is false. |  | String |
| **password** (security) | The password of the Conjur user, used with the username option when neither authToken nor apiKey is set. The component sends it in the Conjur authenticate request, in place of an API key. |  | String |
| **username** (security) | The login of the Conjur user or host to authenticate as, for example admin or host/myapp. It is used together with the apiKey option or the password option. |  | String |
| **verifySsl** (security) | Whether to verify the SSL certificate and the host name of the CyberArk Conjur server. Setting it to false trusts any server, so use it only for testing. | true | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.cyberark-vault.`

All 14 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **account** (producer) | **Required** The Conjur organization account, which is part of the path of every request to the Conjur REST API. Not used when the conjurClient option is set. |  | String |
| **configuration** (producer) | The configuration that the endpoints of the component share: each endpoint starts from a copy of it. |  | CyberArkVaultConfiguration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs. getSecret reads the value of the secret into the message body. createSecret stores the message body, or the CamelCyberArkVaultSecretValue header, as a new value of a variable that is declared in Conjur policy. The CamelCyberArkVaultOperation header replaces this option.

Enum values:

-   getSecret
    
-   createSecret
    





 | getSecret | CyberArkVaultOperations |
| **secretId** (producer) | **Deprecated** The ID of the secret. It has no effect on the component. Deprecation note: This option has no effect, because the URI path of every endpoint sets the ID of the secret. Set the ID of the secret in the endpoint URI, or with the CamelCyberArkVaultSecretId header. |  | String |
| **url** (producer) | **Required** The base URL of the Conjur server, for example [https://conjur.example.com](https://conjur.example.com). The component appends the paths of the Conjur REST API, such as /authn and /secrets, to it. Not used when the conjurClient option is set. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **conjurClient** (advanced) | To use a custom ConjurClient, for example #myClient from the registry. When set, the url, account, credential and SSL options are not used, and the endpoint does not close the client. |  | ConjurClient |
| **apiKey** (security) | The API key of the Conjur user or host given by the username option. The component exchanges it for an access token, and again when Conjur rejects the token. Used when the authToken option is not set. |  | String |
| **authToken** (security) | A Conjur access token, as returned by the Conjur authenticate request, which the component sends Base64-encoded in the Authorization header. It takes precedence over apiKey and password. The component cannot renew it, so the requests fail once the token has expired. |  | String |
| **certificatePath** (security) | Path of a file with the SSL certificate to trust when connecting to CyberArk Conjur, for example the certificate of a private CA, in PEM or DER format. The certificates in the file are trusted instead of the default trust store of the JVM. A path of the file system, or a resource with the file: or classpath: prefix, for example classpath:conjur-ca.pem. Other prefixes, such as http:, are not supported. Not used when verifySsl is false. |  | String |
| **password** (security) | The password of the Conjur user, used with the username option when neither authToken nor apiKey is set. The component sends it in the Conjur authenticate request, in place of an API key. |  | String |
| **username** (security) | The login of the Conjur user or host to authenticate as, for example admin or host/myapp. It is used together with the apiKey option or the password option. |  | String |
| **verifySsl** (security) | Whether to verify the SSL certificate and the host name of the CyberArk Conjur server. Setting it to false trusts any server, so use it only for testing. | true | boolean |

## Message Headers

The CyberArk Vault component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelCyberArkVaultOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-cyberark-vault/latest/org/apache/camel/component/cyberark/vault/CyberArkVaultConstants.html#OPERATION) | 
The operation to perform: getSecret or createSecret. Overrides the operation option.

Enum values:

-   getSecret
    
-   createSecret
    





 |  | CyberArkVaultOperations |
| **CamelCyberArkVaultSecretId** (producer) Constant: [`SECRET_ID`](https://javadoc.io/doc/org.apache.camel/camel-cyberark-vault/latest/org/apache/camel/component/cyberark/vault/CyberArkVaultConstants.html#SECRET_ID) | The ID of the Conjur variable (secret) to read or write, which overrides the secretId option. The producer also sets it on the result of getSecret and createSecret. |  | String |
| **CamelCyberArkVaultSecretVersion** (producer) Constant: [`SECRET_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-cyberark-vault/latest/org/apache/camel/component/cyberark/vault/CyberArkVaultConstants.html#SECRET_VERSION) | The version of the secret that getSecret reads. Without this header, getSecret reads the latest version. The producer keeps it on the result when it was given. |  | String |
| **CamelCyberArkVaultSecretValue** (producer) Constant: [`SECRET_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-cyberark-vault/latest/org/apache/camel/component/cyberark/vault/CyberArkVaultConstants.html#SECRET_VALUE) | The value that createSecret stores. Without this header the message body is stored. |  | String |

## Message Body

The message body at each side of the CyberArk Vault component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
getSecret, the default operation, does not read the body. createSecret stores the body as text, unless the CamelCyberArkVaultSecretValue header is set: bytes, a stream or a file are read as text, a Map or a POJO is stored as its toString(), so marshal it first, and no body fails.

-   With `operation=createSecret`: `text`, `bytes`, `stream` or `file`
    





 |
| **Producer output** | `text` (`java.lang.String`) | 

The value of the secret as text for getSecret: unmarshal a JSON secret to read its fields. createSecret leaves the body unchanged.

-   With `operation=createSecret`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).