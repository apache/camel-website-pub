# Secrets and Vaults

A password does not belong in `application.properties`, as that file ends up in Git, in the image and on many laptops. Put a placeholder there, and keep the password in one of these places:

  
| Place | Good for | Example |
| --- | --- | --- |
| Environment variable | Development, and platforms that fill it from a safe place. Always works, needs no extra JAR. | `{{env:DB_PASSWORD}}` |
| Kubernetes Secret | Applications on Kubernetes, without anything else to run | `{{secret:orders/password}}`, or as an environment variable of the pod |
| Vault | Many applications, passwords that change, and a record of who has read what | `{{hashicorp:secret:orders#password}}` |
| The file itself, encrypted | When there is no other place. You still need one password to read the others. | `ENC(…​)`, see [Jasypt](../components/next/others/jasypt.md) |

## Use a vault

This is an example with HashiCorp Vault. The others work in the same way.

1.  Say where the vault is, and how to log in. The login itself comes from the environment:
    
    ```properties
    camel.vault.hashicorp.scheme = https
    camel.vault.hashicorp.host = vault.example.com
    camel.vault.hashicorp.port = 8200
    camel.vault.hashicorp.token = {{env:VAULT_TOKEN}}
    ```
    
2.  Use the secret, in the same file or in a route:
    
    ```properties
    camel.component.paho-mqtt5.password = {{hashicorp:secret:orders#password}}
    ```
    
3.  Add the JAR of the vault, here `camel-hashicorp-vault`. The Camel CLI does this for you.
    

To try it on your machine, start a vault with the [Camel CLI](camel-jbang-dev-services.md), and put a secret in it. The vault forgets everything when it stops:

```bash
camel infra run hashicorp vault

docker exec -e VAULT_ADDR=http://localhost:8200 -e VAULT_TOKEN=myToken camel-hashicorp-vault \
    vault kv put secret/orders user=scott password=tiger
```

The scheme is then `http`, the host `localhost`, and the token `myToken`.

> **Tip**
> The token is now the secret that you must keep safe. In the cloud and on Kubernetes, use a login without any password, where the platform vouches for your application. The table below has the option for each vault.

## Which vaults

   
| Vault and prefix | JAR | Login without a password | Notices a changed secret |
| --- | --- | --- | --- |
| [AWS Secrets Manager](#_aws_secrets_manager) `aws:` | [camel-aws-secrets-manager](../components/4.22.x/aws-secrets-manager-component.md) | `defaultCredentialsProvider` | Asks AWS CloudTrail, or reads an SQS queue |
| [AWS Parameter Store](#_aws_parameter_store) `aws-parameterstore:` | [camel-aws-parameter-store](../components/4.22.x/aws-parameter-store-component.md) | `defaultCredentialsProvider` | No |
| [Azure Key Vault](#_azure_key_vault) `azure:` | [camel-azure-key-vault](../components/4.22.x/azure-key-vault-component.md) | `azureIdentityEnabled` | Gets events from Azure Event Hubs |
| [CyberArk Conjur](#_cyberark_conjur) `cyberark:` | [camel-cyberark-vault](../components/4.22.x/cyberark-vault-component.md) | \- | Reads the secrets again and compares |
| [Google Secret Manager](#_google_secret_manager) `gcp:` | [camel-google-secret-manager](../components/4.22.x/google-secret-manager-component.md) | `useDefaultInstance` | Gets events from Google Pub/Sub |
| [HashiCorp Vault](#_hashicorp_vault) `hashicorp:` | [camel-hashicorp-vault](../components/4.22.x/hashicorp-vault-component.md) | `authentication`, such as `kubernetes` | Asks the vault for the version |
| [IBM Secrets Manager](#_ibm_secrets_manager) `ibm:` | [camel-ibm-secrets-manager](../components/4.22.x/ibm-secrets-manager-component.md) | \- | Gets events from IBM Event Streams |
| [Kubernetes Secrets and ConfigMaps](#_kubernetes_secrets_and_configmaps) `secret:`, `configmap:` | [camel-kubernetes](../components/4.22.x/kubernetes-secrets-component.md) | The service account of the pod | Watches Kubernetes |
| [Spring Cloud Config](#_spring_cloud_config) `spring-config:` | [camel-spring-cloud-config](../components/4.22.x/others/spring-cloud-config.md) | \- | Asks the server |
| [SQL database](#_sql_database) `sql:` | [camel-sql](../components/4.22.x/sql-component.md) | \- | No |

## Write the placeholder

AWS Secrets Manager, Azure, CyberArk, Google, HashiCorp and IBM have the same form. Only the prefix is different. HashiCorp and IBM have one more part: HashiCorp the engine, which is `secret` in most vaults, and IBM the secret group, such as `default`.

 
| Placeholder | Gives |
| --- | --- |
| `{{aws:orders}}` | The secret `orders` |
| `{{aws:orders#password}}` | The field `password` of the secret `orders`, when the secret is JSON with several values |
| `{{aws:orders#password:changeit}}` | The same, or `changeit`. Read [the next section](#_when_the_vault_does_not_answer) before you use this. |
| `{{hashicorp:secret:orders#password}}` | With the engine |
| `{{ibm:default:orders#password}}` | With the secret group |

The other vaults have a form of their own, see their sections below.

### Version Syntax

HashiCorp Vault, IBM Secrets Manager and CyberArk Conjur can return a specific version of a secret, with the `@` suffix:

```text
{{hashicorp:secret:route@2}}                              (1)
{{hashicorp:secret:route:defaultValue@2}}                 (2)
{{hashicorp:secret:database#username:admin@2}}            (3)
{{ibm:default:route@2}}                                   (4)
{{cyberark:route@2}}                                      (5)
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>HashiCorp: secret <code>route</code> at version 2, from the <code>secret</code> engine.</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>HashiCorp: secret <code>route</code> at version 2, with a default value.</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td>HashiCorp: field <code>username</code> of secret <code>database</code> at version 2.</td></tr><tr><td><i class="conum" data-value="4"></i><b>4</b></td><td>IBM: secret <code>route</code> at version 2, from the <code>default</code> secret group.</td></tr><tr><td><i class="conum" data-value="5"></i><b>5</b></td><td>CyberArk: secret <code>route</code> at version 2.</td></tr></tbody></table>

## When the vault does not answer

Camel reads the secrets at startup. What happens when that fails, tested with HashiCorp Vault:

  
| Situation | Without a default value | With a default value |
| --- | --- | --- |
| The vault is down | Camel does not start: `Error getting secret from vault using key: orders` | **Camel starts, and uses the default value** |
| The vault refuses the login | Camel does not start: the same, with `403 Forbidden` | **Camel starts, and uses the default value** |
| There is no such secret, or no such field | Camel does not start: `returned null value which is not allowed` | Camel starts, and uses the default value |
| The vault goes down later | Camel goes on. It has the secrets already. | The same |
> **Warning**
> Do not give a password a default value. When the vault is down for a moment, Camel starts with the wrong password, and the errors then come from the database or the broker, not from the vault.

## When a secret changes

Without more settings, Camel uses the values it has read at startup until you restart it. For many applications that is good enough: change the secret, then restart them one after the other.

With `refreshEnabled`, Camel notices the change, and reloads:

```properties
camel.vault.hashicorp.refreshEnabled = true
```

![What a changed secret reaches. Camel notices the change in the vault and reloads, after the messages in progress. Placeholders in routes and endpoints, and camel.component options, get the new value. A bean gets it when it asks for it again. Other beans, such as a DataSource, keep the old value.](_images/vault-secret-change.svg)

-   The routes stop and start again. Messages in progress finish first, within the [shutdown time-out](graceful-shutdown.md). What routes keep in memory is lost, such as the groups of an [Aggregate](../components/4.22.x/eips/aggregate-eip.md) without a repository.
    
-   All instances of the application reload at about the same time.
    
-   When the vault goes down, Camel logs a warning at each check, and goes on with the values it has.
    

See [Context Reload](context-reload.md) for more.

> **Important**
> Let the old password work for some time after the change. Camel needs a moment to notice, and messages in progress still use the old one.

> **Note**
> The Camel CLI before version 4.25 starts the refresh of HashiCorp, IBM, CyberArk and Spring Cloud Config only when the JAR is there from the start, such as with `--dep=camel:hashicorp-vault`.

### A database password that changes

A `DataSource` is a bean, so it keeps the password it was made with. This is worse than it sounds: at the reload, the [SQL component](../components/next/others/sql-connections.md#_when_the_password_changes) closes the connections of the pool, and the pool then opens new ones **with the old password**. From then on, every message fails.

HikariCP (since version 7) can ask for the login each time it opens a connection. Write a small class that answers:

```java
import com.zaxxer.hikari.HikariCredentialsProvider;
import com.zaxxer.hikari.util.Credentials;
import org.apache.camel.CamelContext;
import org.apache.camel.CamelContextAware;

public class DatabaseLogin implements HikariCredentialsProvider, CamelContextAware {

    private CamelContext camelContext;

    @Override
    public Credentials getCredentials() {
        return Credentials.of(
                camelContext.resolvePropertyPlaceholders("{{hashicorp:secret:orders#user}}"),
                camelContext.resolvePropertyPlaceholders("{{hashicorp:secret:orders#password}}"));
    }

    @Override
    public CamelContext getCamelContext() {
        return camelContext;
    }

    @Override
    public void setCamelContext(CamelContext camelContext) {
        this.camelContext = camelContext;
    }
}
```

And give it to the pool, in place of `username` and `password`:

```properties
camel.beans.login = #class:DatabaseLogin
camel.beans.orders = #class:com.zaxxer.hikari.HikariDataSource
camel.beans.orders.jdbcUrl = jdbc:postgresql://db.example.com:5432/orders
camel.beans.orders.credentialsProvider = #bean:login
```

For your own beans, implement `SecretRotationAware`. Camel calls it during the reload, see [Re-authenticating on rotated secrets](context-reload.md#_re_authenticating_on_rotated_secrets).

### Settings for the refresh

All of these start with the name of the vault, such as `camel.vault.aws.`:

 
| Option | What it does |
| --- | --- |
| `secrets` | More secrets to look at, separated by comma. Those that the placeholders have used are always looked at. With CyberArk, it is a filter: only these secrets cause a reload. |
| `refreshPeriod` | How often to ask, in milliseconds. For AWS 30 seconds, for HashiCorp and CyberArk 60 seconds. Azure, Google and IBM send events, so there it is not the time until Camel notices. |
| `refreshMaxReloadAttempts` | How often to try again when a reload fails, 10 by default. See [When a reload fails](#_when_a_reload_fails). |

`refreshEnabled` turns on the context reload too, so you do not need `camel.main.context-reload-enabled`.

While Camel runs, `camel get vault` shows when it has checked and reloaded, for AWS, Azure, Google, HashiCorp and Kubernetes.

### When a reload fails

Automatic secret refresh gives up after a number of consecutive failed reloads of the full `CamelContext`. The default is 10. Set another positive value on the vault that performs the refresh:

```properties
camel.vault.aws.refreshMaxReloadAttempts=20
camel.vault.azure.refreshMaxReloadAttempts=20
camel.vault.gcp.refreshMaxReloadAttempts=20
camel.vault.hashicorp.refreshMaxReloadAttempts=20
camel.vault.ibm.refreshMaxReloadAttempts=20
camel.vault.cyberark.refreshMaxReloadAttempts=20
```

The environment variables use the prefix of the vault, for example `CAMEL_VAULT_GCP_REFRESH_MAX_RELOAD_ATTEMPTS`. Camel validates the option while it reads the configuration, before the refresh tasks start. A successful reload resets the count of consecutive failures. When the limit is reached, Camel logs the current update and handles it as a terminal failure, according to how the vault acknowledges notifications. The retry budget is then reset, so later secret rotations are still processed.

> **Important**
> A terminal failure does not mean that the new secret value was applied. Fix the cause and rotate the secret again, or reconcile the application as needed.

-   AWS Secrets Manager: the current CloudTrail event is marked as seen, or its SQS notification is deleted, when the budget runs out. Polling retries follow the `camel.vault.aws.refreshPeriod` cycle.
    
-   Azure Key Vault: the pending Event Hubs notification IDs are terminated, and the affected partitions can checkpoint. Timer-driven retries are paced by `camel.vault.azure.refreshPeriod`; a later Event Hubs delivery is a fresh opportunity.
    
-   Google Secret Manager: a failed Pub/Sub notification is NACKed immediately. The redelivery timing comes from the retry policy of the Pub/Sub subscription, not from `camel.vault.gcp.refreshPeriod`. Configure the subscription with an exponential-backoff retry policy to avoid rapid repeated reloads of the full context: without it, Pub/Sub may redeliver immediately and use up the retry budget within a short time. When the budget runs out, the current notification is acknowledged, and later rotations get a fresh retry budget.
    
-   HashiCorp Vault: the observed version is advanced for the terminal update; later versions start a fresh retry budget. Polling retries follow the `camel.vault.hashicorp.refreshPeriod` cycle.
    
-   IBM Secrets Manager: failed records stay uncommitted between retries, and are retried no sooner than `camel.vault.ibm.refreshPeriod`. The record is committed when the budget runs out.
    
-   CyberArk Conjur: the changed fingerprint is recorded when the budget runs out; later fingerprint changes start a new retry budget. Polling retries follow the `camel.vault.cyberark.refreshPeriod` cycle.
    

These mechanisms keep the notification or checkpoint behavior of each vault; they do not give an exactly-once guarantee across vaults. Kubernetes Secrets, Kubernetes ConfigMaps and Spring Cloud Config keep their own refresh behavior, and this bounded retry policy does not apply to them. A component that caches its own client or TLS resources must implement and test its own `SecretRotationAware` callback if it needs the refresh to recreate them.

## Settings for each vault

You can set the options in `application.properties`, or as environment variables with the names given here. Before Camel 4.25, `CAMEL_VAULT_HASHICORP_PORT` has no effect, so set the port in the file.

### AWS Secrets Manager

  
| Property | Environment variable | Value |
| --- | --- | --- |
| `camel.vault.aws.region` | `CAMEL_VAULT_AWS_REGION` | Always needed |
| `camel.vault.aws.defaultCredentialsProvider` | `CAMEL_VAULT_AWS_USE_DEFAULT_CREDENTIALS_PROVIDER` | `true` for the [default login of AWS](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html), such as the role of the pod or the machine |
| `camel.vault.aws.profileCredentialsProvider` | `CAMEL_VAULT_AWS_USE_PROFILE_CREDENTIALS_PROVIDER` | `true` for a profile of the AWS CLI |
| `camel.vault.aws.profileName` | `CAMEL_VAULT_AWS_PROFILE_NAME` | The name of the profile |
| `camel.vault.aws.accessKey` | `CAMEL_VAULT_AWS_ACCESS_KEY` | For a login with a key |
| `camel.vault.aws.secretKey` | `CAMEL_VAULT_AWS_SECRET_KEY` | For a login with a key |

With `refreshEnabled`, Camel asks AWS CloudTrail for changes of the secrets. CloudTrail must be on, and the user needs the permission to read it.

#### Read the changes from a queue

Instead of polling, you can have AWS EventBridge send the changes to an AWS SQS queue.

On the AWS side, create the following resources:

-   an AWS CloudTrail trail
    
-   an AWS SQS queue
    
-   an EventBridge rule such as the following, which selects the events of AWS Secrets Manager:
    

```json
{
  "source": ["aws.secretsmanager"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventSource": ["secretsmanager.amazonaws.com"]
  }
}
```

Set the SQS queue as the target of the EventBridge rule, and allow the rule to write to the queue. For that, define a JSON file such as:

```json
{
    "Policy": "{\"Version\":\"2012-10-17\",\"Id\":\"<queue_arn>/SQSDefaultPolicy\",\"Statement\":[{\"Sid\": \"EventsToMyQueue\", \"Effect\": \"Allow\", \"Principal\": {\"Service\": \"events.amazonaws.com\"}, \"Action\": \"sqs:SendMessage\", \"Resource\": \"<queue_arn>\", \"Condition\": {\"ArnEquals\": {\"aws:SourceArn\": \"<eventbridge_rule_arn>\"}}}]}"
}
```

Replace `queue_arn` and `eventbridge_rule_arn`, save the file as `policy.json`, and run the following command with the AWS CLI:

```bash
aws sqs set-queue-attributes --queue-url <queue_url> --attributes file://policy.json
```

where `queue_url` is the URL of the SQS queue you created.

On the Camel side, turn on the SQS notification with the following properties:

```properties
camel.vault.aws.refreshEnabled=true
camel.vault.aws.refreshPeriod=60000
camel.vault.aws.secrets=Secret
camel.vault.aws.useSqsNotification=true
camel.vault.aws.sqsQueueUrl=<queue_url>
```

Whenever a `PutSecretValue` event happens for the secret named `Secret`, a message is put on the SQS queue. Camel consumes it and reloads the context.

### AWS Parameter Store

The login is the one of [AWS Secrets Manager](#_aws_secrets_manager). Use the name of the parameter. A `SecureString` is decrypted:

```text
{{aws-parameterstore:/orders/database/password}}
{{aws-parameterstore:/orders/url:http://localhost:8080}}
```

The second one has a default value.

### Azure Key Vault

  
| Property | Environment variable | Value |
| --- | --- | --- |
| `camel.vault.azure.vaultName` | `CAMEL_VAULT_AZURE_VAULT_NAME` | Always needed |
| `camel.vault.azure.azureIdentityEnabled` | `CAMEL_VAULT_AZURE_IDENTITY_ENABLED` | `true` for Azure Identity, such as a managed identity |
| `camel.vault.azure.tenantId` | `CAMEL_VAULT_AZURE_TENANT_ID` | For a login with a client secret |
| `camel.vault.azure.clientId` | `CAMEL_VAULT_AZURE_CLIENT_ID` | For a login with a client secret |
| `camel.vault.azure.clientSecret` | `CAMEL_VAULT_AZURE_CLIENT_SECRET` | For a login with a client secret |

For the refresh, the vault must send its events to Azure Event Hubs. Camel reads them from there, and keeps its position in a Blob container:

```properties
camel.vault.azure.refreshEnabled = true
camel.vault.azure.eventhubConnectionString = {{env:EVENTHUB_CONNECTION}}
camel.vault.azure.blobAccountName = orders
camel.vault.azure.blobContainerName = checkpoints
camel.vault.azure.blobAccessKey = {{env:BLOB_ACCESS_KEY}}
```

### CyberArk Conjur

  
| Property | Environment variable | Value |
| --- | --- | --- |
| `camel.vault.cyberark.url` | `CAMEL_VAULT_CYBERARK_URL` | Always needed, such as `[https://conjur.example.com](https://conjur.example.com)` |
| `camel.vault.cyberark.account` | `CAMEL_VAULT_CYBERARK_ACCOUNT` | Always needed |
| `camel.vault.cyberark.username` | `CAMEL_VAULT_CYBERARK_USERNAME` | The user |
| `camel.vault.cyberark.apiKey` | `CAMEL_VAULT_CYBERARK_API_KEY` | The key of the user, or use the password |
| `camel.vault.cyberark.password` | `CAMEL_VAULT_CYBERARK_PASSWORD` | The password of the user, or use the key |

Conjur needs a policy with the secrets (variables) before you can set them.

With `refreshEnabled`, Camel reads the secrets that `cyberark:` placeholders have used again and again, and compares them. It keeps only a fingerprint (SHA-256), not the value. Placeholders with `@version` are not looked at.

### Google Secret Manager

  
| Property | Environment variable | Value |
| --- | --- | --- |
| `camel.vault.gcp.projectId` | `CAMEL_VAULT_GCP_PROJECT_ID` | Always needed |
| `camel.vault.gcp.useDefaultInstance` | `CAMEL_VAULT_GCP_USE_DEFAULT_INSTANCE` | `true` for the [default login of Google Cloud](https://cloud.google.com/docs/authentication/production), such as the service account of the pod or the machine |
| `camel.vault.gcp.serviceAccountKey` | `CAMEL_VAULT_GCP_SERVICE_ACCOUNT_KEY` | The key file, such as `file:/etc/gcp/orders.json` |

The service account needs the permission to read the secrets.

For the refresh, the secrets must send their events to a Google Pub/Sub topic. Camel reads them with a subscription, and the service account needs the permission for that too:

```properties
camel.vault.gcp.refreshEnabled = true
camel.vault.gcp.subscriptionName = orders-secrets
```

### HashiCorp Vault

  
| Property | Environment variable | Value |
| --- | --- | --- |
| `camel.vault.hashicorp.host` | `CAMEL_VAULT_HASHICORP_HOST` | Always needed |
| `camel.vault.hashicorp.port` | `CAMEL_VAULT_HASHICORP_PORT` | Always needed |
| `camel.vault.hashicorp.scheme` | `CAMEL_VAULT_HASHICORP_SCHEME` | `https` or `http` |
| `camel.vault.hashicorp.token` | `CAMEL_VAULT_HASHICORP_TOKEN` | For a login with a token |
| `camel.vault.hashicorp.cloud` | `CAMEL_VAULT_HASHICORP_CLOUD` | `true` for a vault in the HashiCorp Cloud |
| `camel.vault.hashicorp.namespace` | `CAMEL_VAULT_HASHICORP_NAMESPACE` | For the HashiCorp Cloud |

Instead of a token, Camel can log in with an AppRole, the service account of a Kubernetes pod, a JWT, a TLS client certificate, or the identity of the application on AWS, Azure or Google Cloud. `authentication` chooses one:

```properties
camel.vault.hashicorp.authentication = approle
camel.vault.hashicorp.roleId = {{env:VAULT_ROLE_ID}}
camel.vault.hashicorp.secretId = {{env:VAULT_SECRET_ID}}
```

The [HashiCorp Vault component](../components/4.22.x/hashicorp-vault-component.md) describes each of them. Camel renews the token before it expires, and logs in again when that is no longer possible. For a vault with a certificate of a private authority, set `camel.vault.hashicorp.trustStore`.

With `refreshEnabled`, Camel asks the vault for the version of each secret, not for the secret itself. In `secrets`, write the name for the engine `secret`, and `engine:name` for another one:

```properties
camel.vault.hashicorp.refreshEnabled = true
camel.vault.hashicorp.secrets = orders/database,kv:orders/broker
```

### IBM Secrets Manager

  
| Property | Environment variable | Value |
| --- | --- | --- |
| `camel.vault.ibm.serviceUrl` | `CAMEL_VAULT_IBM_SERVICE_URL` | Always needed |
| `camel.vault.ibm.token` | `CAMEL_VAULT_IBM_TOKEN` | Always needed |

These options are for the placeholders only. The operations of the component have their own `token` and `serviceUrl`.

For the refresh, the events must go to IBM Event Streams, where Camel reads them:

  
| Property | Environment variable | Value |
| --- | --- | --- |
| `camel.vault.ibm.eventStreamBootstrapServers` | `CAMEL_VAULT_IBM_EVENTSTREAM_BOOTSTRAP_SERVERS` | The addresses, separated by comma |
| `camel.vault.ibm.eventStreamTopic` | `CAMEL_VAULT_IBM_EVENTSTREAM_TOPIC` | The topic with the events |
| `camel.vault.ibm.eventStreamUsername` | `CAMEL_VAULT_IBM_EVENTSTREAM_USERNAME` | The user |
| `camel.vault.ibm.eventStreamPassword` | `CAMEL_VAULT_IBM_EVENTSTREAM_PASSWORD` | The password |
| `camel.vault.ibm.eventStreamGroupId` | `CAMEL_VAULT_IBM_EVENTSTREAM_CONSUMER_GROUP_ID` | The consumer group |
| `camel.vault.ibm.eventStreamConsumerPollTimeout` | `CAMEL_VAULT_IBM_EVENTSTREAM_CONSUMER_POLL_TIMEOUT` | In milliseconds, 3000 by default |

### Kubernetes Secrets and ConfigMaps

The `camel-kubernetes` component reads Kubernetes Secrets and ConfigMaps. Refer to a key of a Secret with the `secret:` prefix, and to a key of a ConfigMap with the `configmap:` prefix, in the form `name/key`:

```text
{{secret:mydb/mypass}}               (1)
{{configmap:myconfig/drink}}         (2)
{{configmap:myconfig/drink:Beer}}    (3)
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>The key <code>mypass</code> of the Secret <code>mydb</code>.</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>The key <code>drink</code> of the ConfigMap <code>myconfig</code>.</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td>The same, with a default value.</td></tr></tbody></table>

`secret-binary:` and `configmap-binary:` read binary values. Camel reads the values from a mount path when one is configured, and else from the Kubernetes API server. When RBAC is enabled on the cluster, the service account of the application needs the permission to read them.

Camel can reload the `CamelContext` when a Secret or ConfigMap changes, with the `camel.vault.kubernetes.*` options for Secrets and the `camel.vault.kubernetescm.*` options for ConfigMaps:

```properties
camel.vault.kubernetes.refreshEnabled = true
camel.vault.kubernetes.secrets = mydb
camel.vault.kubernetescm.refreshEnabled = true
camel.vault.kubernetescm.configmaps = myconfig
```

See the [Kubernetes Secrets](../components/4.22.x/kubernetes-secrets-component.md) and [Kubernetes ConfigMap](../components/4.22.x/kubernetes-config-maps-component.md) components for the details.

### Spring Cloud Config

The `camel-spring-cloud-config` component reads properties from a Spring Cloud Config server, with the `spring-config:` prefix:

```text
{{spring-config:my.property.name}}
```

Configure the server with the `camel.vault.springConfig.*` options:

```properties
camel.vault.springConfig.uris = http://config-server:8888
camel.vault.springConfig.username = configUser
camel.vault.springConfig.password = configPass
camel.vault.springConfig.label = latest
camel.vault.springConfig.refreshEnabled = true
```

With `refreshEnabled`, Camel checks the server every `refreshPeriod` (30 seconds by default), and reloads the `CamelContext` when a property that it read has changed. See the [Spring Cloud Config component](../components/4.22.x/others/spring-cloud-config.md) for the details.

### SQL database

Secrets can also be kept in a table of a SQL database, one row per secret, such as:

```sql
CREATE TABLE SECRETS (SECRET_KEY VARCHAR(255) PRIMARY KEY, SECRET_VALUE VARCHAR(255));
```

Configure the table, its columns and the connection to the database in the `application.properties` file. Either name a `DataSource` bean of the registry (as a plain bean name, without `#bean:`):

```properties
camel.vault.sql.dataSource = myDataSource
camel.vault.sql.table = SECRETS
camel.vault.sql.keyColumn = SECRET_KEY
camel.vault.sql.valueColumn = SECRET_VALUE
```

or give the JDBC URL and the credentials, which are then used to open a connection for each lookup. Put the credentials in `username` and `password`, not in the URL: the URL is not masked in logs and consoles.

```properties
camel.vault.sql.url = jdbc:postgresql://localhost:5432/vault
camel.vault.sql.username = myUser
camel.vault.sql.password = myPassword
camel.vault.sql.table = SECRETS
camel.vault.sql.keyColumn = SECRET_KEY
camel.vault.sql.valueColumn = SECRET_VALUE
```

The options can also be set with environment variables: `CAMEL_VAULT_SQL_DATA_SOURCE`, `CAMEL_VAULT_SQL_URL`, `CAMEL_VAULT_SQL_USERNAME`, `CAMEL_VAULT_SQL_PASSWORD`, `CAMEL_VAULT_SQL_DRIVER_CLASS_NAME`, `CAMEL_VAULT_SQL_TABLE`, `CAMEL_VAULT_SQL_KEY_COLUMN` and `CAMEL_VAULT_SQL_VALUE_COLUMN`. When `CAMEL_VAULT_SQL_DATA_SOURCE` or `CAMEL_VAULT_SQL_URL` is set, all the connection options (data source, URL, username, password and driver class name) are read from the environment variables and the `camel.vault.sql.*` connection properties are not used, so the two never point to different databases. The table and the columns are read from their environment variables when set, or else from their properties, so the database can come from the environment and the table from `application.properties`. When a data source is set, the URL options are not used.

The `DataSource` bean is looked up when the first `{{sql:…​}}` placeholder is resolved, so it must be in the registry by then. Placeholders in routes and in `camel.component.*` options are fine, but Camel Main resolves the `camel.main.*` options before it binds the `camel.beans.*` beans: for `{{sql:…​}}` placeholders in those options, use the URL options.

You can then refer to a secret with the `sql:` prefix in the `{{ }}` syntax:

```text
{{sql:dbPassword}}        (1)
{{sql:dbPassword:admin}}  (2)
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>The value of the row whose key column is <code>dbPassword</code>. Fails if there is no such row, or its value is NULL.</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>The same, or <code>admin</code> when there is no such row, its value is NULL, or the database cannot be reached (a warning is logged then). A table or column that does not exist, and the errors in the <code>camel.vault.sql.*</code> options, fail also with a default value. An empty default value (<code>{{sql:dbPassword:}}</code>) is used only when there is no such row.</td></tr></tbody></table>

The SQL vault does not interpret the field (`#`) and version (`@`) forms of the other vaults: they are part of the key, so `{{sql:db#user}}` looks for the key `db#user`. A key cannot contain `:`, which starts the default value. The SQL vault has no secret refresh. A key that is stored in more than one row is an error, also with a default value. The table and column names must be plain SQL names (the table may have a schema, as `schema.table`), as they are written into the query; the key is always a parameter of the query. The names are not quoted, so a reserved word of the database (such as `KEY` or `VALUE` in H2 and MySQL) fails as a column name: prefer names such as `SECRET_KEY`.

> **Warning**
> The secrets are plain values in an ordinary table, not in a hardened vault. Give the database user of Camel only the `SELECT` privilege on that table, and restrict who else can read it.

## More

-   [Security Policy Enforcement](security-policy.md), which finds passwords in plain text
    
-   [Masking sensitive values](security.md#_masking_sensitive_values) in logs
    
-   [TLS](tls.md), with certificates from a vault