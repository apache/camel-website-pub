# Security

Camel offers security at several levels: on the route, on the payload, on the endpoints and on the configuration. You can use each of them alone or combine them.

> **Note**
> This page describes the security **features** that Camel offers to route authors and operators.
>
> -   For the project’s **security model** (who is trusted, where the trust boundaries are, what counts as a framework vulnerability and what is operator responsibility), see [Security Model](security-model.md).
>     
> -   Camel also checks the configuration at startup for insecure settings, such as plain-text secrets, disabled certificate validation, unsafe deserialization and development features in production. See [Security Policy Enforcement](security-policy.md).

![The four layers of Camel security around a route: route security with a policy around a segment of the route, payload security with a data format that decrypts and verifies the body, endpoint security with TLS on the consumer and the producer, and configuration security with a secret that a placeholder reads from a vault at startup](_images/security-layers.svg)

  
| Category | What it protects | Where to start |
| --- | --- | --- |
| [Route Security](#_route_security) | Who may run a route, or a segment of a route: authentication and authorization. | `AuthorizationPolicy` implementations, such as OPA, Keycloak or Shiro |
| [Payload Security](#_payload_security) | The message itself: encryption and signatures at the payload level. | Data formats such as Crypto, PGP, PQC and XML Security |
| [Endpoint Security](#_endpoint_security) | The connection: TLS for consumers and producers, and the security features of each component. | The [JSSE Utility](camel-configuration-utilities.md) (`SSLContextParameters`) |
| [Configuration Security](#_configuration_security) | Secrets in the configuration: passwords, tokens and keys. | Vaults, Jasypt and masking of sensitive values |

## Route Security

Camel secures routes with [policies](route-policy.md). A policy wraps a route, or a segment of it, and runs before the processors inside it. This is how cross-cutting concerns, such as security and transactions, are applied to a route.

The components below offer an `org.apache.camel.spi.AuthorizationPolicy` that you use with the `policy` EIP. Bind the policy as a bean and refer to it by its name:

**Java**

```java
from("platform-http:/orders")
    .policy("opaPolicy")
        .to("direct:handleOrder")
    .end();
```

**XML**

```xml
<route>
    <from uri="platform-http:/orders"/>
    <policy ref="opaPolicy">
        <to uri="direct:handleOrder"/>
    </policy>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders
      steps:
        - policy:
            ref: opaPolicy
            steps:
              - to:
                  uri: direct:handleOrder
```

When a policy denies the exchange, it fails with a `CamelAuthorizationException`, so the processors inside the policy do not run. Handle the exception with `onException` like any other error.

  
| Policy | Component | What it checks |
| --- | --- | --- |
| `ShiroSecurityPolicy` | [Shiro](../components/4.22.x/others/shiro.md) | Authenticates the subject with Apache Shiro, and checks its roles and permissions. |
| `SpringSecurityAuthorizationPolicy` | [Spring Security](../components/4.22.x/others/spring-security.md) | Checks the Spring Security `Authentication` of the exchange with an `AuthorizationManager`. |
| `KeycloakSecurityPolicy` | [Keycloak](../components/4.22.x/others/keycloak-security.md) | Validates the caller’s Keycloak access token, and checks its roles and permissions. |
| `OpaSecurityPolicy` | [OPA](../components/next/opa-component.md) | Asks Open Policy Agent (a server or an embedded WebAssembly policy) whether the exchange may proceed. |
| `OpenFgaSecurityPolicy` | [OpenFGA](../components/next/openfga-component.md) | Asks OpenFGA whether a subject has a relation to an object (relationship-based access control). |
| `CedarSecurityPolicy` | [Cedar](../components/next/cedar-component.md) | Evaluates embedded Cedar policies for the principal, action and resource of the exchange. An evaluation error also denies. |
| `SpiffeSecurityPolicy` | [SPIFFE](../components/next/spiffe-component.md) | Authorizes the peer SPIFFE ID, taken from the client certificate verified by mutual TLS. |
| `SpiffeJwtSecurityPolicy` | [SPIFFE](../components/next/spiffe-component.md) | Validates an incoming JWT-SVID for the configured audiences, and authorizes its SPIFFE identity. |
> **Tip**
> The policies compose. For example, `SpiffeSecurityPolicy` answers "is the peer who they claim to be", and an OPA or OpenFGA policy inside it answers "may they do this". OPA, OpenFGA and SPIFFE also report each decision as an event, see [Authorization observations](authorization-observability.md).

### Restricting dynamic endpoints

`toD` computes its endpoint URI at runtime. A route that puts message content in that URI, such as `toD("${header.target}")`, can end up calling any component on the classpath. The `allowedSchemes` option takes a comma-separated allow-list of component schemes, and rejects any other:

```java
from("direct:start")
    .toD().allowedSchemes("http,https").uri("${header.target}");
```

The other EIPs with a dynamic endpoint (`enrich`, `pollEnrich`, `wireTap`, `recipientList`, `routingSlip` and `dynamicRouter`) have the same option. See [Restricting the allowed component schemes](../components/4.22.x/eips/toD-eip.md#_restricting_the_allowed_component_schemes).

> **Warning**
> Do not build an endpoint URI from untrusted message content without such an allow-list. Also remove the `Camel*` headers of messages from untrusted senders with `removeHeaders("Camel*")`, see [Deployment hardening](security-model.md#_deployment_hardening).

### Verified TLS client certificates

With mutual TLS, an HTTP consumer can tell a route which client certificate the TLS handshake verified. The consumers of `netty-http`, `jetty`, `servlet`, `undertow` and `platform-http` (with the Vert.x engine) put an `org.apache.camel.spi.TlsPeerCertificateProvider` in the `CamelTlsPeerCertificates` exchange property (`TlsPeerCertificateProvider.EXCHANGE_PROPERTY`):

```java
TlsPeerCertificateProvider peer = exchange.getProperty(
        TlsPeerCertificateProvider.EXCHANGE_PROPERTY, TlsPeerCertificateProvider.class);
if (peer != null) {
    // the chain verified by the TLS handshake, leaf first
    X509Certificate client = peer.getPeerCertificates()[0];
}
```

The property is set only on an exchange that arrived over TLS. `getPeerCertificates()` throws an `SSLPeerUnverifiedException` when the client presented no certificate. On a plain connection the property is absent.

> **Note**
> The chain always comes from the TLS session of the server, never from a request header. Behind a reverse proxy that terminates TLS there is no verified client certificate: the connection then comes from the proxy, not from the client. A custom consumer that publishes this property must follow the same rule. The [SPIFFE](../components/next/spiffe-component.md) security policy uses this property to authorize the peer.

### OAuth bearer tokens

The [OAuth](../components/4.22.x/others/oauth.md) component configures identity providers as named profiles, with the `camel.oauth.<profile>.*` properties. Components refer to a profile with their `oauthProfile` option:

-   On an HTTP consumer, such as `platform-http`, `netty-http`, `servlet`, `jetty` or `undertow`, the profile validates the `Authorization: Bearer` token of each request before the route runs. A request without a valid token gets an HTTP 401 response. See [Incoming Bearer Token Validation](../components/4.22.x/others/oauth.md#_incoming_bearer_token_validation).
    
-   On a producer, such as `http`, `openai` or `docling`, the profile obtains a token from the identity provider and sends it with the request. See [Named Profiles](../components/4.22.x/others/oauth.md#_named_profiles_multiple_identity_providers).
    

## Payload Security

Camel can encrypt, decrypt and sign a whole payload, or only parts of it. The following data formats do so with [marshal](../components/4.22.x/eips/marshal-eip.md) and [unmarshal](../components/4.22.x/eips/unmarshal-eip.md):

-   [Crypto](../components/4.22.x/dataformats/crypto-dataformat.md)
    
-   [PGP](../components/4.22.x/dataformats/pgp-dataformat.md)
    
-   [Post Quantum Cryptography](../components/4.22.x/dataformats/pqc-dataformat.md)
    
-   [XML Security](../components/4.22.x/dataformats/xmlSecurity-dataformat.md)
    

## Endpoint Security

Many components secure their endpoints themselves: with TLS on the connection, and with the authentication and authorization features of the protocol. See [TLS](tls.md) for how to serve HTTPS, trust a private certificate authority and use mutual TLS. The [JSSE Utility](camel-configuration-utilities.md) configures TLS for most of them in the same way, with `SSLContextParameters`. With Camel Main, the `camel.ssl.*` options configure one global `SSLContextParameters`, which a component uses when its `useGlobalSslContextParameters` option is enabled.

### Post-Quantum Cryptography

Camel provides Post-Quantum Cryptography (PQC) protection at two layers that complement each other:

-   **Transport layer (TLS).** On a JDK that offers a hybrid post-quantum key exchange group such as `X25519MLKEM768`, the `SSLContext` that Camel creates from `SSLContextParameters` prefers it. This protects connections against harvest-now-decrypt-later attacks. It applies to the components that use that `SSLContext`; a few components hand the key and trust material to a TLS stack of their own, which applies only part of the settings. See [PQC TLS Configuration](camel-configuration-utilities.md#_post_quantum_cryptography_pqc_tls_configuration) for the full configuration guide, and [Components with their own TLS stack](camel-configuration-utilities.md#_components_with_their_own_tls_stack) for what each of those components honors.
    
-   **Message layer.** The [PQC component](../components/4.22.x/pqc-component.md) and the [PQC data format](../components/4.22.x/dataformats/pqc-dataformat.md) encrypt and sign message payloads with post-quantum algorithms (ML-KEM, ML-DSA, SLH-DSA, and more). This protects the data independently of the transport.
    

## Configuration Security

The [Properties](../components/4.22.x/properties-component.md) component externalizes configuration values to property files. Those values often contain sensitive information, such as user names and passwords. Camel offers three ways to keep them safe:

-   Encrypt the values in the property files with [Jasypt](../components/next/others/jasypt.md). Camel decrypts each `ENC(…​)` value when it reads it. With Camel Main and the Camel CLI, configure it with the `camel.security.jasypt.*` options.
    
-   Keep the secrets out of the files, and read them from a vault. See [Configuration Security using Vaults](#_configuration_security_using_vaults).
    
-   Read them from environment variables, with the `{{env:NAME}}` placeholder.
    

### Masking sensitive values

Camel masks the values of sensitive options, such as `password`, `secretKey` or `accessToken`, in logs, in the startup summary of the configuration and in the developer consoles. It recognizes them by a built-in list of keywords. When your configuration has other sensitive names, add them with `camel.main.additionalSensitiveKeywords`, separated by comma:

```properties
camel.main.additionalSensitiveKeywords = pin,licenseCode
```

> **Tip**
> The security policy uses the same keywords to find plain-text secrets, so an additional keyword is also checked by the `secret` category of [Security Policy Enforcement](security-policy.md).

### Configuration Security using Vaults

A vault keeps the secrets outside the application. Camel reads a secret when a property placeholder refers to it, so the secret never needs to appear in a property file.

   
| Vault | Placeholder prefix | Reload on refresh | Component |
| --- | --- | --- | --- |
| AWS Secrets Manager | `aws:` | Yes | [camel-aws-secrets-manager](../components/4.22.x/aws-secrets-manager-component.md) |
| AWS Systems Manager Parameter Store | `aws-parameterstore:` | No | [camel-aws-parameter-store](../components/4.22.x/aws-parameter-store-component.md) |
| Azure Key Vault | `azure:` | Yes | [camel-azure-key-vault](../components/4.22.x/azure-key-vault-component.md) |
| CyberArk Conjur | `cyberark:` | Yes | [camel-cyberark-vault](../components/4.22.x/cyberark-vault-component.md) |
| Google Secret Manager | `gcp:` | Yes | [camel-google-secret-manager](../components/4.22.x/google-secret-manager-component.md) |
| Hashicorp Vault | `hashicorp:` | Yes | [camel-hashicorp-vault](../components/4.22.x/hashicorp-vault-component.md) |
| IBM Secrets Manager | `ibm:` | Yes | [camel-ibm-secrets-manager](../components/4.22.x/ibm-secrets-manager-component.md) |
| Kubernetes Secrets | `secret:`, `secret-binary:` | Yes | [camel-kubernetes](../components/4.22.x/kubernetes-secrets-component.md) |
| Kubernetes ConfigMaps | `configmap:`, `configmap-binary:` | Yes | [camel-kubernetes](../components/4.22.x/kubernetes-config-maps-component.md) |
| Spring Cloud Config | `spring-config:` | Yes | [camel-spring-cloud-config](../components/4.22.x/others/spring-cloud-config.md) |
| SQL database (a table of key/value secrets) | `sql:` | No | [camel-sql](../components/4.22.x/sql-component.md) |

Add the JAR of the component to your application, and configure the access to the vault with its `camel.vault.*` options, as described below.

#### Vault Usage Syntax

The AWS Secrets Manager, Azure Key Vault, CyberArk Conjur, Google Secret Manager, Hashicorp Vault and IBM Secrets Manager vaults share the same placeholder syntax. The prefix chooses the vault. Replace `<prefix>` with the prefix from the table above:

```text
{{<prefix>:secretName}}                        (1)
{{<prefix>:secretName:defaultValue}}           (2)
{{<prefix>:secretName#fieldName}}              (3)
{{<prefix>:secretName#fieldName:defaultValue}} (4)
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>Look up the secret value. Fails if the secret does not exist.</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>Look up the secret value, and fall back to <code>defaultValue</code> if the secret does not exist.</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td>Look up one field of a JSON secret.</td></tr><tr><td><i class="conum" data-value="4"></i><b>4</b></td><td>Look up one field, with a default value.</td></tr></tbody></table>

The other vaults have a syntax of their own: see [Using AWS Systems Manager Parameter Store](#_using_aws_systems_manager_parameter_store), [Using Kubernetes Secrets and ConfigMaps](#_using_kubernetes_secrets_and_configmaps), [Using Spring Cloud Config](#_using_spring_cloud_config) and [Using a SQL database as Vault](#_using_a_sql_database_as_vault).

For example, take a JSON secret named `database`:

```json
{
  "username": "admin",
  "password": "password123",
  "engine": "postgres",
  "host": "127.0.0.1",
  "port": "3128",
  "dbname": "db"
}
```

You can access its fields with the `#` syntax:

**Java**

```java
from("direct:start")
  .log("Username is {{aws:database#username}}")
  .log("Password is {{aws:database#password:secret}}");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <log message="Username is {{aws:database#username}}"/>
    <log message="Password is {{aws:database#password:secret}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - log:
            message: "Username is {{aws:database#username}}"
        - log:
            message: "Password is {{aws:database#password:secret}}"
```

The examples use the `aws:` prefix, but the same syntax works with `azure:`, `cyberark:`, `gcp:`, `hashicorp:` and `ibm:`.

> **Warning**
> The examples log a secret to show the syntax. Do not log secrets in a real application.

##### Version Syntax

Hashicorp Vault, IBM Secrets Manager and CyberArk Conjur can return a specific version of a secret, with the `@` suffix:

```text
{{hashicorp:secret:route@2}}                              (1)
{{hashicorp:route:defaultValue@2}}                        (2)
{{hashicorp:secret:database#username:admin@2}}            (3)
{{ibm:default:route@2}}                                   (4)
{{cyberark:route@2}}                                      (5)
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>Hashicorp: secret <code>route</code> at version 2, from the <code>secret</code> engine.</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>Hashicorp: secret <code>route</code> at version 2, with a default value.</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td>Hashicorp: field <code>username</code> of secret <code>database</code> at version 2.</td></tr><tr><td><i class="conum" data-value="4"></i><b>4</b></td><td>IBM: secret <code>route</code> at version 2, from the <code>default</code> secret group.</td></tr><tr><td><i class="conum" data-value="5"></i><b>5</b></td><td>CyberArk: secret <code>route</code> at version 2.</td></tr></tbody></table>

#### Using AWS Vault

To use AWS Secrets Manager, provide the _accessKey_, the _secretKey_ and the _region_. You can set them as environment variables before you start the application:

```bash
export CAMEL_VAULT_AWS_ACCESS_KEY=accessKey
export CAMEL_VAULT_AWS_SECRET_KEY=secretKey
export CAMEL_VAULT_AWS_REGION=region
```

Or in the `application.properties` file:

```properties
camel.vault.aws.accessKey = accessKey
camel.vault.aws.secretKey = secretKey
camel.vault.aws.region = region
```

To use the [AWS default credentials provider](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html) instead, set:

```bash
export CAMEL_VAULT_AWS_USE_DEFAULT_CREDENTIALS_PROVIDER=true
export CAMEL_VAULT_AWS_REGION=region
```

Or in the `application.properties` file:

```properties
camel.vault.aws.defaultCredentialsProvider = true
camel.vault.aws.region = region
```

You can also use the credentials of an AWS profile:

```bash
export CAMEL_VAULT_AWS_USE_PROFILE_CREDENTIALS_PROVIDER=true
export CAMEL_VAULT_AWS_PROFILE_NAME=test-account
export CAMEL_VAULT_AWS_REGION=region
```

Or in the `application.properties` file:

```properties
camel.vault.aws.profileCredentialsProvider = true
camel.vault.aws.profileName = test-account
camel.vault.aws.region = region
```

You can then refer to a secret with the `aws:` prefix in the `{{ }}` syntax. See [Vault Usage Syntax](#_vault_usage_syntax) for the full syntax.

Add the `camel-aws-secrets-manager` JAR to your Camel application.

#### Using AWS Systems Manager Parameter Store

AWS Systems Manager Parameter Store uses the same `camel.vault.aws.*` credentials as AWS Secrets Manager (see [Using AWS Vault](#_using_aws_vault)). Refer to a parameter by its name with the `aws-parameterstore:` prefix. A `SecureString` parameter is decrypted:

```text
{{aws-parameterstore:/myapp/database/password}}
{{aws-parameterstore:/myapp/config/endpoint:http://localhost:8080}}
```

The second form returns the default value when the parameter does not exist.

Add the `camel-aws-parameter-store` JAR to your Camel application. See the [AWS Parameter Store component](../components/4.22.x/aws-parameter-store-component.md) for more details.

#### Using GCP Vault

To use Google Secret Manager, provide a _serviceAccountKey_ file and the GCP _projectId_. You can set them as environment variables before you start the application:

```bash
export CAMEL_VAULT_GCP_SERVICE_ACCOUNT_KEY=file:////path/to/service.accountkey
export CAMEL_VAULT_GCP_PROJECT_ID=projectId
```

Or in the `application.properties` file:

```properties
camel.vault.gcp.serviceAccountKey = file:////path/to/service.accountkey
camel.vault.gcp.projectId = projectId
```

To use the [GCP default client instance](https://cloud.google.com/docs/authentication/production) instead, set:

```bash
export CAMEL_VAULT_GCP_USE_DEFAULT_INSTANCE=true
export CAMEL_VAULT_GCP_PROJECT_ID=projectId
```

Or in the `application.properties` file:

```properties
camel.vault.gcp.useDefaultInstance = true
camel.vault.gcp.projectId = projectId
```

You can then refer to a secret with the `gcp:` prefix in the `{{ }}` syntax. See [Vault Usage Syntax](#_vault_usage_syntax) for the full syntax.

There are two requirements:

-   Add the `camel-google-secret-manager` JAR to your Camel application.
    
-   Give the service account permissions on the secrets, for example to access the secret payload, or to administer Secret Manager.
    

#### Using Azure Key Vault

To use Azure Key Vault, provide the credentials as environment variables:

```bash
export CAMEL_VAULT_AZURE_TENANT_ID=tenantId
export CAMEL_VAULT_AZURE_CLIENT_ID=clientId
export CAMEL_VAULT_AZURE_CLIENT_SECRET=clientSecret
export CAMEL_VAULT_AZURE_VAULT_NAME=vaultName
```

Or in the `application.properties` file:

```properties
camel.vault.azure.tenantId = tenantId
camel.vault.azure.clientId = clientId
camel.vault.azure.clientSecret = clientSecret
camel.vault.azure.vaultName = vaultName
```

Or use Azure Identity:

```bash
export CAMEL_VAULT_AZURE_IDENTITY_ENABLED=true
export CAMEL_VAULT_AZURE_VAULT_NAME=vaultName
```

Or in the `application.properties` file:

```properties
camel.vault.azure.azureIdentityEnabled = true
camel.vault.azure.vaultName = vaultName
```

You can then refer to a secret with the `azure:` prefix in the `{{ }}` syntax. See [Vault Usage Syntax](#_vault_usage_syntax) for the full syntax.

Add the `camel-azure-key-vault` JAR to your Camel application.

#### Using Hashicorp Vault

To use Hashicorp Vault, provide the credentials as environment variables:

```bash
export CAMEL_VAULT_HASHICORP_TOKEN=token
export CAMEL_VAULT_HASHICORP_HOST=host
export CAMEL_VAULT_HASHICORP_PORT=port
export CAMEL_VAULT_HASHICORP_SCHEME=http/https
```

Or in the `application.properties` file:

```properties
camel.vault.hashicorp.token = token
camel.vault.hashicorp.host = host
camel.vault.hashicorp.port = port
camel.vault.hashicorp.scheme = scheme
```

If the Hashicorp Vault instance runs on Hashicorp Cloud, two more options are required:

```bash
export CAMEL_VAULT_HASHICORP_CLOUD=true
export CAMEL_VAULT_HASHICORP_NAMESPACE=namespace
```

Or in the `application.properties` file:

```properties
camel.vault.hashicorp.cloud = true
camel.vault.hashicorp.namespace = namespace
```

Instead of a token, Camel can log in with an AppRole, with the service account of a Kubernetes pod, with a JWT (such as a workload identity token), with a TLS client certificate, or with the identity of the application on AWS, Azure or Google Compute Engine. `camel.vault.hashicorp.authentication` chooses the login. For a Vault whose certificate is signed by a private CA, `camel.vault.hashicorp.trustStore` sets the certificates to trust. For example:

```properties
camel.vault.hashicorp.host = host
camel.vault.hashicorp.port = port
camel.vault.hashicorp.scheme = https
camel.vault.hashicorp.authentication = approle
camel.vault.hashicorp.roleId = {{env:VAULT_ROLE_ID}}
camel.vault.hashicorp.secretId = {{env:VAULT_SECRET_ID}}
```

Camel renews the token before it expires, and logs in again when the token can no longer be renewed. The [HashiCorp Vault component](../components/4.22.x/hashicorp-vault-component.md) describes each login and its options.

You can then refer to a secret with the `hashicorp:` prefix in the `{{ }}` syntax. Hashicorp Vault also supports [version-specific lookups](#_version_syntax) with the `@` suffix. See [Vault Usage Syntax](#_vault_usage_syntax) for the full syntax.

Add the `camel-hashicorp-vault` JAR to your Camel application.

#### Using IBM Secrets Manager Vault

To use IBM Secrets Manager, provide the credentials as environment variables:

```bash
export CAMEL_VAULT_IBM_TOKEN=token
export CAMEL_VAULT_IBM_SERVICE_URL=serviceUrl
```

Or in the `application.properties` file:

```properties
camel.vault.ibm.token = token
camel.vault.ibm.serviceUrl = serviceUrl
```

> **Note**
> The `camel.vault.ibm` options apply only to the IBM Secrets Manager property placeholders. When you use the `operation` option of the component to create, get or list secrets, set its `token` and `serviceUrl` options.

IBM Secrets Manager organizes secrets in _secret groups_. The syntax includes the group name (such as `default`): `{{ibm:default:secretName}}`, `{{ibm:default:secretName:fallback}}`, `{{ibm:default:secretName#field}}` and `{{ibm:default:secretName#field:fallback}}`. IBM also supports [version-specific lookups](#_version_syntax) with the `@` suffix. See [Vault Usage Syntax](#_vault_usage_syntax) for the full syntax.

Add the `camel-ibm-secrets-manager` JAR to your Camel application.

#### Using CyberArk Conjur Vault

To use CyberArk Conjur, provide the credentials as environment variables:

```bash
export CAMEL_VAULT_CYBERARK_URL=https://conjur.example.com
export CAMEL_VAULT_CYBERARK_ACCOUNT=myaccount
export CAMEL_VAULT_CYBERARK_USERNAME=admin
export CAMEL_VAULT_CYBERARK_API_KEY=3ahx8dy3...
```

Or in the `application.properties` file:

```properties
camel.vault.cyberark.url = https://conjur.example.com
camel.vault.cyberark.account = myaccount
camel.vault.cyberark.username = admin
camel.vault.cyberark.apiKey = 3ahx8dy3...
```

Or log in with a user name and a password:

```bash
export CAMEL_VAULT_CYBERARK_URL=https://conjur.example.com
export CAMEL_VAULT_CYBERARK_ACCOUNT=myaccount
export CAMEL_VAULT_CYBERARK_USERNAME=admin
export CAMEL_VAULT_CYBERARK_PASSWORD=secretpassword
```

Or in the `application.properties` file:

```properties
camel.vault.cyberark.url = https://conjur.example.com
camel.vault.cyberark.account = myaccount
camel.vault.cyberark.username = admin
camel.vault.cyberark.password = secretpassword
```

> **Note**
> CyberArk Conjur requires the secrets (variables) to be defined in a policy file before they can be set.

You can then refer to a secret with the `cyberark:` prefix in the `{{ }}` syntax. CyberArk also supports [version-specific lookups](#_version_syntax) with the `@` suffix. See [Vault Usage Syntax](#_vault_usage_syntax) for the full syntax.

Add the `camel-cyberark-vault` JAR to your Camel application.

> **Tip**
> On Kubernetes, fill the environment variables with the credentials of a vault from a Secret, so they do not appear in the image or in the deployment descriptor. You can also [set a Secret property placeholder](using-propertyplaceholder.md#_resolving_property_placeholders_on_cloud) that is resolved only at runtime.

#### Using Kubernetes Secrets and ConfigMaps

The `camel-kubernetes` component reads Kubernetes Secrets and ConfigMaps. Refer to a key of a Secret with the `secret:` prefix, and to a key of a ConfigMap with the `configmap:` prefix, in the form `name/key`:

```text
{{secret:mydb/mypass}}               (1)
{{configmap:myconfig/drink}}         (2)
{{configmap:myconfig/drink:Beer}}    (3)
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>The key <code>mypass</code> of the Secret <code>mydb</code>.</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>The key <code>drink</code> of the ConfigMap <code>myconfig</code>.</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td>The same, with a default value.</td></tr></tbody></table>

`secret-binary:` and `configmap-binary:` read binary values. Camel reads the values from a mount path when one is configured, and else from the Kubernetes API server. When RBAC is enabled on the cluster, the service account of the application needs the permission to read them.

Camel can reload the `CamelContext` when a Secret or ConfigMap changes, with the `camel.vault.kubernetes.` **options for Secrets and the `camel.vault.kubernetescm.`** options for ConfigMaps:

```properties
camel.vault.kubernetes.refreshEnabled = true
camel.vault.kubernetes.secrets = mydb
camel.vault.kubernetescm.refreshEnabled = true
camel.vault.kubernetescm.configmaps = myconfig
camel.main.context-reload-enabled = true
```

See the [Kubernetes Secrets](../components/4.22.x/kubernetes-secrets-component.md) and [Kubernetes ConfigMap](../components/4.22.x/kubernetes-config-maps-component.md) components for the details.

#### Using Spring Cloud Config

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

#### Using a SQL database as Vault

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

The `DataSource` bean is looked up when the first `{{sql:…​}}` placeholder is resolved, so it must be in the registry by then. Placeholders in routes and in `camel.component.` **options are fine, but Camel Main resolves the `camel.main.`** options before it binds the `camel.beans.*` beans: for `{{sql:…​}}` placeholders in those options, use the URL options.

You can then refer to a secret with the `sql:` prefix in the `{{ }}` syntax:

```text
{{sql:dbPassword}}        (1)
{{sql:dbPassword:admin}}  (2)
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>The value of the row whose key column is <code>dbPassword</code>. Fails if there is no such row, or its value is NULL.</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>The same, or <code>admin</code> when there is no such row, its value is NULL, or the database cannot be reached (a warning is logged then). A table or column that does not exist, and the errors in the <code>camel.vault.sql.*</code> options, fail also with a default value. An empty default value (<code>{{sql:dbPassword:}}</code>) is used only when there is no such row.</td></tr></tbody></table>

The SQL vault does not interpret the field (`#`) and version (`@`) forms of the other vaults: they are part of the key, so `{{sql:db#user}}` looks for the key `db#user`. A key cannot contain `:`, which starts the default value. The SQL vault has no secret refresh. A key that is stored in more than one row is an error, also with a default value. The table and column names must be plain SQL names (the table may have a schema, as `schema.table`), as they are written into the query; the key is always a parameter of the query. The names are not quoted, so a reserved word of the database (such as `KEY` or `VALUE` in H2 and MySQL) fails as a column name: prefer names such as `SECRET_KEY`.

> **Warning**
> The secrets are plain values in an ordinary table, not in a hardened vault. Give the database user of Camel only the `SELECT` privilege on that table, and restrict who else can read it.

Add the `camel-sql` JAR to your Camel application.

### Reloading the CamelContext on secret refresh

When a secret changes in the vault, Camel can reload the `CamelContext`, so that the routes use the new value. Turn it on with `camel.main.context-reload-enabled = true` and the `refreshEnabled` option of the vault. Each vault finds out about changes in its own way, as described below.

#### Automatic Camel context reloading on Secret Refresh while using AWS Secrets Manager

Use the usual credentials of the AWS Secrets Manager vault (see [Using AWS Vault](#_using_aws_vault)), for example with environment variables:

```bash
export CAMEL_VAULT_AWS_USE_DEFAULT_CREDENTIALS_PROVIDER=true
export CAMEL_VAULT_AWS_REGION=region
```

or as Camel Main properties:

```properties
camel.vault.aws.defaultCredentialsProvider = true
camel.vault.aws.region = region
```

You can also use the _accessKey_, _secretKey_ and _region_ instead of the default credentials provider chain.

To turn on the automatic refresh, add:

```properties
camel.vault.aws.refreshEnabled=true
camel.vault.aws.refreshPeriod=60000
camel.vault.aws.secrets=Secret
camel.main.context-reload-enabled = true
```

`camel.vault.aws.refreshEnabled` turns on the automatic context reload, `camel.vault.aws.refreshPeriod` is the interval between two checks for update events, and `camel.vault.aws.secrets` is a regular expression of the secrets to track.

`camel.vault.aws.secrets` is optional: when it is not set, Camel tracks all the secrets that `aws:` placeholders looked up.

Add the `camel-aws-secrets-manager` JAR to your Camel application.

#### Automatic Camel context reloading on Secret Refresh while using AWS Secrets Manager with EventBridge and AWS SQS Services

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
camel.main.context-reload-enabled = true
camel.vault.aws.useSqsNotification=true
camel.vault.aws.sqsQueueUrl=<queue_url>
```

Whenever a `PutSecretValue` event happens for the secret named `Secret`, a message is put on the SQS queue. Camel consumes it and reloads the context.

#### Automatic Camel context reloading on Secret Refresh while using Google Secret Manager

Use the usual credentials of the Google Secret Manager vault (see [Using GCP Vault](#_using_gcp_vault)), for example with environment variables:

```bash
export CAMEL_VAULT_GCP_USE_DEFAULT_INSTANCE=true
export CAMEL_VAULT_GCP_PROJECT_ID=projectId
```

or as Camel Main properties:

```properties
camel.vault.gcp.useDefaultInstance = true
camel.vault.gcp.projectId = projectId
```

You can also give the path to a service account key file instead of using the default instance.

To turn on the automatic refresh, add:

```properties
camel.vault.gcp.projectId= projectId
camel.vault.gcp.refreshEnabled=true
camel.vault.gcp.refreshPeriod=60000
camel.vault.gcp.secrets=hello*
camel.vault.gcp.subscriptionName=subscriptionName
camel.main.context-reload-enabled = true
```

`camel.vault.gcp.refreshEnabled` turns on the automatic context reload, `camel.vault.gcp.refreshPeriod` is the interval between two checks for update events, and `camel.vault.gcp.secrets` is a regular expression of the secrets to track.

`camel.vault.gcp.secrets` is optional: when it is not set, Camel tracks all the secrets that `gcp:` placeholders looked up.

`camel.vault.gcp.subscriptionName` is the name of the subscription to the Google Pub/Sub topic of the tracked secrets.

This uses the notifications of Google Secret Manager: each secret can have up to ten Google Pub/Sub topics, which receive the events of the life cycle of the secret.

There are two requirements:

-   Add the `camel-google-secret-manager` JAR to your Camel application.
    
-   Give the service account permissions on the secrets (for example to access the secret payload, or to administer Secret Manager) and on Pub/Sub.
    

#### Automatic Camel context reloading on Secret Refresh while using Azure Key Vault

Use the usual credentials of the Azure Key Vault vault (see [Using Azure Key Vault](#_using_azure_key_vault)), for example with environment variables:

```bash
export CAMEL_VAULT_AZURE_TENANT_ID=tenantId
export CAMEL_VAULT_AZURE_CLIENT_ID=clientId
export CAMEL_VAULT_AZURE_CLIENT_SECRET=clientSecret
export CAMEL_VAULT_AZURE_VAULT_NAME=vaultName
```

or as Camel Main properties:

```properties
camel.vault.azure.tenantId = tenantId
camel.vault.azure.clientId = clientId
camel.vault.azure.clientSecret = clientSecret
camel.vault.azure.vaultName = vaultName
```

Or with Azure Identity, as environment variables:

```bash
export CAMEL_VAULT_AZURE_IDENTITY_ENABLED=true
export CAMEL_VAULT_AZURE_VAULT_NAME=vaultName
```

or in the `application.properties` file:

```properties
camel.vault.azure.azureIdentityEnabled = true
camel.vault.azure.vaultName = vaultName
```

To turn on the automatic refresh, add:

```properties
camel.vault.azure.refreshEnabled=true
camel.vault.azure.refreshPeriod=60000
camel.vault.azure.secrets=Secret
camel.vault.azure.eventhubConnectionString=eventhub_conn_string
camel.vault.azure.blobAccountName=blob_account_name
camel.vault.azure.blobContainerName=blob_container_name
camel.vault.azure.blobAccessKey=blob_access_key
camel.main.context-reload-enabled = true
```

`camel.vault.azure.refreshEnabled` turns on the automatic context reload, `camel.vault.azure.refreshPeriod` is the interval between two checks for update events, and `camel.vault.azure.secrets` is a regular expression of the secrets to track.

`camel.vault.azure.eventhubConnectionString` is the connection string of the Event Hub that sends the notifications. `camel.vault.azure.blobAccountName`, `camel.vault.azure.blobContainerName` and `camel.vault.azure.blobAccessKey` configure the Azure Storage Blob checkpoint store that Azure Event Hubs needs.

`camel.vault.azure.secrets` is optional: when it is not set, Camel tracks all the secrets that `azure:` placeholders looked up.

Add the `camel-azure-key-vault` JAR to your Camel application.

#### Automatic Camel context reloading on Secret Refresh while using IBM Secrets Manager

Use the IBM Event Streams credentials together with the usual credentials of the IBM Secrets Manager vault (see [Using IBM Secrets Manager Vault](#_using_ibm_secrets_manager_vault)), for example with environment variables:

```bash
export CAMEL_VAULT_IBM_TOKEN=token
export CAMEL_VAULT_IBM_SERVICE_URL=serviceUrl
export CAMEL_VAULT_IBM_EVENTSTREAM_BOOTSTRAP_SERVERS=bootstrapServers
export CAMEL_VAULT_IBM_EVENTSTREAM_TOPIC=topic
export CAMEL_VAULT_IBM_EVENTSTREAM_USERNAME=token
export CAMEL_VAULT_IBM_EVENTSTREAM_PASSWORD=password
export CAMEL_VAULT_IBM_EVENTSTREAM_CONSUMER_GROUP_ID=groupId
export CAMEL_VAULT_IBM_EVENTSTREAM_CONSUMER_POLL_TIMEOUT=3000
```

or as Camel Main properties:

```properties
camel.vault.ibm.token = token
camel.vault.ibm.serviceUrl = serviceUrl
camel.vault.ibm.eventStreamBootstrapServers = bootstrapServers
camel.vault.ibm.eventStreamTopic = topic
camel.vault.ibm.eventStreamUsername = token
camel.vault.ibm.eventStreamPassword = password
camel.vault.ibm.eventStreamGroupId = groupId
camel.vault.ibm.eventStreamConsumerPollTimeout=3000
```

To turn on the automatic refresh, add:

```properties
camel.vault.ibm.refreshEnabled=true
camel.vault.ibm.secrets=Secret
camel.main.context-reload-enabled = true
```

`camel.vault.ibm.refreshEnabled` turns on the automatic context reload, and `camel.vault.ibm.secrets` is a regular expression of the secrets to track.

`camel.vault.ibm.eventStreamBootstrapServers` is the comma-separated list of bootstrap servers of IBM Event Streams. `camel.vault.ibm.eventStreamTopic`, `camel.vault.ibm.eventStreamUsername`, `camel.vault.ibm.eventStreamPassword`, `camel.vault.ibm.eventStreamGroupId` and `camel.vault.ibm.eventStreamConsumerPollTimeout` configure how Camel connects to IBM Event Streams and consumes the events of the secrets.

`camel.vault.ibm.secrets` is optional: when it is not set, Camel tracks all the secrets that `ibm:` placeholders looked up.

Add the `camel-ibm-secrets-manager` JAR to your Camel application.

#### Automatic Camel context reloading on Secret Refresh while using Hashicorp Vault

Use the usual credentials of the Hashicorp Vault vault (see [Using Hashicorp Vault](#_using_hashicorp_vault)), for example with environment variables:

```bash
export CAMEL_VAULT_HASHICORP_TOKEN=token
export CAMEL_VAULT_HASHICORP_HOST=host
export CAMEL_VAULT_HASHICORP_PORT=port
export CAMEL_VAULT_HASHICORP_SCHEME=http/https
```

or as Camel Main properties:

```properties
camel.vault.hashicorp.token = token
camel.vault.hashicorp.host = host
camel.vault.hashicorp.port = port
camel.vault.hashicorp.scheme = scheme
```

To turn on the automatic refresh, add:

```properties
camel.vault.hashicorp.refreshEnabled=true
camel.vault.hashicorp.refreshPeriod=60000
camel.vault.hashicorp.secrets=database,api-keys
camel.main.context-reload-enabled = true
```

`camel.vault.hashicorp.refreshEnabled` turns on the automatic context reload, `camel.vault.hashicorp.refreshPeriod` is the interval between two checks (60000 ms by default), and `camel.vault.hashicorp.secrets` is a comma-separated list of the secret names (or patterns) to check.

Write the secret names as follows:

-   `mysecret` or `path/to/secret` tracks a secret in the default `secret` engine.
    
-   `myengine:mysecret` or `myengine:path/to/secret` tracks a secret in the `myengine` engine (`:` separates the engine from the path).
    
-   A pattern such as `database*` matches several secrets.
    

For example, to track the secret `omsecret/test` in the default `secret` engine and `myapp/credentials` in a custom `kv` engine:

```properties
camel.vault.hashicorp.secrets=omsecret/test,kv:myapp/credentials
```

`camel.vault.hashicorp.secrets` is optional: when it is not set, Camel tracks all the secrets that `hashicorp:` placeholders looked up.

Add the `camel-hashicorp-vault` JAR to your Camel application.

##### How the Refresh Mechanism Works

Unlike the cloud secret managers (AWS, GCP, Azure), which send event notifications, Hashicorp Vault has no native notification of secret changes. Camel therefore **polls**:

1.  **Metadata polling**: the refresh task periodically queries the metadata endpoint of Hashicorp Vault (`/v1/<engine>/metadata/<secret>`) for each tracked secret.
    
2.  **Version tracking**: it compares the `current_version` field to detect changes.
    
3.  **Change detection**: when the version changes, it reloads the Camel context.
    
4.  **Efficiency**: it queries only the metadata, not the secret content, so the polling is lightweight.
    

For example, when a secret named `database` is updated in Vault:

-   The metadata endpoint returns `"current_version": 5`.
    
-   When `current_version` is `6` at the next check, Camel reloads the context.
    
-   The refresh period (60 seconds by default) decides how quickly Camel sees the change.
    

This works with all Hashicorp Vault deployments (on-premise, cloud, enterprise and open source), without extra infrastructure.

#### Automatic Camel context reloading on Secret Refresh while using CyberArk Conjur

CyberArk Conjur has no feed of secret updates. When refresh is enabled, Camel periodically polls the latest (unversioned) values of the secrets that `cyberark:` placeholders have already resolved. The task compares SHA-256 fingerprints, and keeps the fingerprints rather than the secret values. A changed fingerprint reloads the `CamelContext`.

```properties
camel.vault.cyberark.refreshEnabled=true
camel.vault.cyberark.refreshPeriod=60000
camel.vault.cyberark.secrets=database-password,client-keystore
camel.main.context-reload-enabled=true
```

`refreshPeriod` is in milliseconds and must be greater than zero. `secrets` is an optional comma-separated filter of secret names, which limits the resolved names that can trigger a reload. Only the latest, unversioned values resolved through `cyberark:` placeholders are polled: version-pinned placeholders (with `@version`) are not. Each polling cycle reads the current value of each tracked secret to compute its fingerprint; the refresh task does not store the values. This is polling, not push notification or durable exactly-once delivery.

#### Secret refresh delivery and bounded retry semantics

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