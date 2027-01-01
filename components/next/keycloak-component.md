# Keycloak

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Keycloak component supports running operations on Keycloak instance and policy enforcements.

-   **Category**: Security, Management
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 4.15
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/keycloak.md), [Quarkus](../../camel-quarkus/next/reference/extensions/keycloak.md) (JVM and native)
-   **Secrets**: [`accessToken`](#_endpoint_query_option_accessToken), [`clientSecret`](#_endpoint_query_option_clientSecret), [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run keycloak` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-keycloak</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-keycloak-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-keycloak</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-keycloak` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Component Features

The Keycloak component provides three main functionalities:

1.  **[Producer Operations](others/keycloak-producer.md)** - Manage Keycloak instances via the Admin API (realms, users, roles, clients, groups, sessions, tokens, and more)
    
2.  **[Consumer Operations](others/keycloak-consumer.md)** - Poll and consume user events and admin events from Keycloak for monitoring, auditing, and event-driven workflows
    
3.  **[Security Policies](others/keycloak-security.md)** - Route-level authorization using Keycloak authentication and authorization services, including role-based access, permission-based access, and OAuth 2.0 token introspection
    

## URI Format

```
keycloak://label[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (52) | [Component Options](#_generated_component) (34) | [Message Headers](#_generated_headers) (67) | [Message Body](#_generated_body)

## Overview

### Producer

The producer supports a comprehensive set of administrative operations on Keycloak via the Admin API, including user management, role management, client management, group management, session management, token management, identity providers, organizations, authorization services, and bulk operations.

See [Keycloak Producer Operations](others/keycloak-producer.md) for the full list of supported operations, configuration details, and examples.

### Consumer

The consumer allows you to poll Keycloak for user events (logins, logouts, registrations) and admin events (resource creates, updates, deletes). It supports filtering by event type, operation type, date range, user, client, and IP address, with built-in fingerprint-based deduplication.

See [Keycloak Consumer Operations](others/keycloak-consumer.md) for configuration, event processing patterns, and examples.

### Security Policies

The security policy provides route-level authorization by validating Keycloak access tokens. It supports role-based and permission-based authorization, local JWT parsing and OAuth 2.0 token introspection (RFC 7662) with pluggable cache implementations.

See [Keycloak Security Policies](others/keycloak-security.md) for configuration, token introspection setup, and examples.

## Usage

### Providing Access Tokens

The security policy expects access tokens to be provided in one of the following ways:

1.  **Header**: `CamelKeycloakAccessToken`
    
2.  **Authorization Header**: `Authorization: Bearer <token>`
    
3.  **Exchange Property**: `CamelKeycloakAccessToken`
    

_Java-only: accessing token from exchange_

```java
// Using header
template.sendBodyAndHeader("direct:protected", "message",
    "CamelKeycloakAccessToken", accessToken);

// Using Authorization header
template.sendBodyAndHeader("direct:protected", "message",
    "Authorization", "Bearer " + accessToken);
```

### Route Examples

**Java**

```java
from("direct:admin-only")
    .policy(adminPolicy)
    .transform().constant("Admin access granted")
    .to("mock:admin");

from("direct:user-or-admin")
    .policy(userPolicy)
    .transform().constant("User access granted")
    .to("mock:user");

from("rest:get:/api/documents")
    .policy(documentsPolicy)
    .to("direct:list-documents");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:admin-only
      steps:
        - policy:
            ref: adminPolicy
        - transform:
            expression:
              constant:
                expression: "Admin access granted"
        - to:
            uri: mock:admin

- route:
    from:
      uri: direct:user-or-admin
      steps:
        - policy:
            ref: userPolicy
        - transform:
            expression:
              constant:
                expression: "User access granted"
        - to:
            uri: mock:user

- route:
    from:
      uri: rest:get:/api/documents
      steps:
        - policy:
            ref: documentsPolicy
        - to:
            uri: direct:list-documents
```

### Federated Identity Operations

Federated identity operations manage the links between a Keycloak user and an external identity provider account (Google, GitHub, a SAML provider, and so on). They are useful for SSO scenarios and for provisioning users with pre-linked IdP accounts during a migration.

-   `addFederatedIdentity` — link a user to an identity provider account.
    
-   `removeFederatedIdentity` — unlink a user from an identity provider.
    
-   `getFederatedIdentities` — list all identity provider links for a user.
    

All three require `CamelKeycloakRealmName` and `CamelKeycloakUserId`. In addition:

-   `addFederatedIdentity` requires `CamelKeycloakIdentityProvider` (the IdP alias) and `CamelKeycloakFederatedUserId` (the user id at the provider). `CamelKeycloakFederatedUsername` is optional — when it is not supplied the external user id is used as the username.
    
-   `removeFederatedIdentity` requires `CamelKeycloakIdentityProvider`.
    

`getFederatedIdentities` sets the out-message body to the `List<FederatedIdentityRepresentation>` of links.

**Java**

```java
from("direct:linkAccount")
    .setHeader(KeycloakConstants.REALM_NAME, constant("myrealm"))
    .setHeader(KeycloakConstants.USER_ID, constant("user-uuid"))
    .setHeader(KeycloakConstants.IDENTITY_PROVIDER, constant("google"))
    .setHeader(KeycloakConstants.FEDERATED_USER_ID, constant("google-account-id"))
    .setHeader(KeycloakConstants.FEDERATED_USERNAME, constant("jane@example.com"))
    .to("keycloak:admin?operation=addFederatedIdentity");

from("direct:listLinks")
    .setHeader(KeycloakConstants.REALM_NAME, constant("myrealm"))
    .setHeader(KeycloakConstants.USER_ID, constant("user-uuid"))
    .to("keycloak:admin?operation=getFederatedIdentities");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:linkAccount
      steps:
        - setHeader:
            name: CamelKeycloakRealmName
            expression:
              constant:
                expression: "myrealm"
        - setHeader:
            name: CamelKeycloakUserId
            expression:
              constant:
                expression: "user-uuid"
        - setHeader:
            name: CamelKeycloakIdentityProvider
            expression:
              constant:
                expression: "google"
        - setHeader:
            name: CamelKeycloakFederatedUserId
            expression:
              constant:
                expression: "google-account-id"
        - to:
            uri: keycloak:admin
            parameters:
              operation: addFederatedIdentity
```

## Configuration Options

  
| Name | Default | Description |
| --- | --- | --- |
| serverUrl |  | Keycloak server URL (e.g., [http://localhost:8080](http://localhost:8080)) |
| realm |  | Keycloak realm name |
| clientId |  | Keycloak client ID |
| clientSecret |  | Keycloak client secret (for client credentials flow) |
| username |  | Username (for resource owner password flow) |
| password |  | Password (for resource owner password flow) |
| requiredRoles | "" | Comma-separated list of required roles (e.g., "admin,user,manager") |
| requiredPermissions | "" | Comma-separated list of required permissions (e.g., "read:documents,write:documents") |
| allRolesRequired | true | Whether ALL roles are required (true) or ANY role (false) |
| allPermissionsRequired | true | Whether ALL permissions are required (true) or ANY permission (false) |
| useResourceOwnerPasswordCredentials | false | Whether to use resource owner password flow |

## Security Considerations

-   Always use HTTPS in production environments
    
-   Store client secrets securely (environment variables, secret management systems)
    
-   Regularly rotate client secrets and user passwords
    
-   Use the principle of least privilege when assigning roles and permissions
    
-   Consider token expiration and refresh strategies
    

## Error Handling

The component throws `CamelAuthorizationException` when:

-   Access token is missing or invalid
    
-   User doesn’t have required roles
    
-   User doesn’t have required permissions
    
-   Keycloak server is unreachable
    
-   Token verification fails
    

**Java**

```java
onException(CamelAuthorizationException.class)
    .handled(true)
    .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(403))
    .transform().constant("Access denied");
```

**YAML**

```yaml
- onException:
    exception:
      - "org.apache.camel.CamelAuthorizationException"
    handled:
      constant:
        expression: "true"
    steps:
      - setHeader:
          name: "CamelHttpResponseCode"
          expression:
            constant:
              expression: "403"
      - transform:
          expression:
            constant:
              expression: "Access denied"
```

## Running Integration Tests

The component includes integration tests that require a running Keycloak instance. These tests are disabled by default and only run when specific system properties are provided.

The integration tests include comprehensive testing for: \* Role-based authorization with different role requirements \* Permission-based authorization using custom claims and scopes \* Public key verification with JWKS endpoint integration \* Combined roles and permissions validation \* Token parsing with and without public key verification \* Different authorization header formats (Bearer token, custom header) \* Token expiration and validity checks \* Error handling for invalid tokens and insufficient privileges

### Starting Keycloak with Docker

#### 1\. Start Keycloak Container

```bash
# Start Keycloak in development mode
docker run -p 8080:8080 -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:latest start-dev
```

#### 2\. Access Keycloak Admin Console

Open your browser to [http://localhost:8080/admin](http://localhost:8080/admin) and login with: - Username: `admin` - Password: `admin`

### Keycloak Configuration for Integration Tests

#### 3\. Create Test Realm

1.  In the Keycloak Admin Console, click **"Add realm"**
    
2.  Set realm name to: `test-realm`
    
3.  Click **"Create"**
    

#### 4\. Create Test Client

1.  In the `test-realm`, go to **Clients** → **"Create client"**
    
2.  Set the following:
    
    -   Client type: `OpenID Connect`
        
    -   Client ID: `test-client`
        
    -   Next → Client authentication: `ON`
        
    -   Authorization: `ON` (optional, for advanced features)
        
    -   Next → Valid redirect URIs: `*`
        
    -   Click **"Save"**
        
    
3.  Go to **Credentials** tab and copy the **Client Secret**
    

#### 5\. Create Test Roles

1.  Go to **Realm roles** → **"Create role"**
    
2.  Create the following roles:
    
    -   `admin-role`
        
    -   `user`
        
    -   `reader`
        
    

#### 6\. Create Test Users

Create three test users with the following configuration:

**User 1: myuser** 1. Go to **Users** → **"Add user"** 2. Set: - Username: `myuser` - Email: `myuser@test.com` - First name: `My` - Last name: `User` - Click **"Create"** 3. Go to **Credentials** tab → **"Set password"** - Password: `pippo123` - Temporary: `OFF` 4. Go to **Role mapping** tab → **"Assign role"** - Assign role: `admin-role`

**User 2: test-user** 1. Create user with: - Username: `test-user` - Password: `user123` (temporary: OFF) - Assign role: `user`

**User 3: reader-user** 1. Create user with: - Username: `reader-user` - Password: `reader123` (temporary: OFF) - Assign role: `reader`

### Running the Integration Tests

#### 7\. Execute Tests with Maven

**Run All Integration Tests:**

```bash
# Run integration tests with required properties
mvn test -Dtest=KeycloakSecurityIT \
  -Dkeycloak.server.url=http://localhost:8080 \
  -Dkeycloak.realm=test-realm \
  -Dkeycloak.client.id=test-client \
  -Dkeycloak.client.secret=YOUR_CLIENT_SECRET
```

**Run Specific Test Categories:**

```bash
# Test only role-based authorization
mvn test -Dtest=KeycloakSecurityIT#testKeycloakSecurityPolicyWithValidAdminToken,testKeycloakSecurityPolicyWithValidUserToken,testKeycloakSecurityPolicyUserCannotAccessAdminRoute \
  -Dkeycloak.server.url=http://localhost:8080 \
  -Dkeycloak.realm=test-realm \
  -Dkeycloak.client.id=test-client \
  -Dkeycloak.client.secret=YOUR_CLIENT_SECRET

# Test only permissions-based authorization
mvn test -Dtest=KeycloakSecurityIT#testKeycloakSecurityPolicyWithPermissions,testKeycloakSecurityPolicyWithScopeBasedPermissions,testKeycloakSecurityPolicyWithCombinedRolesAndPermissions \
  -Dkeycloak.server.url=http://localhost:8080 \
  -Dkeycloak.realm=test-realm \
  -Dkeycloak.client.id=test-client \
  -Dkeycloak.client.secret=YOUR_CLIENT_SECRET

# Test only public key verification
mvn test -Dtest=KeycloakSecurityIT#testKeycloakSecurityPolicyWithPublicKeyVerification,testParseTokenDirectlyWithPublicKey \
  -Dkeycloak.server.url=http://localhost:8080 \
  -Dkeycloak.realm=test-realm \
  -Dkeycloak.client.id=test-client \
  -Dkeycloak.client.secret=YOUR_CLIENT_SECRET
```

Replace `YOUR_CLIENT_SECRET` with the actual client secret from step 4.

**Run Manual Producer Tests:**

The `KeycloakProducerIT` test contains manual integration tests for producer operations. These tests are disabled by default and require explicit activation:

```bash
# Run manual producer integration tests
mvn test -Dtest=KeycloakProducerIT \
  -Dmanual.keycloak.test=true \
  -Dkeycloak.server.url=http://localhost:8080 \
  -Dkeycloak.realm=master \
  -Dkeycloak.username=admin \
  -Dkeycloak.password=admin
```

> **Note**
> The `-Dmanual.keycloak.test=true` flag is required to run `KeycloakProducerIT` tests. Without this flag, the tests will be skipped even if other Keycloak properties are provided. This prevents the tests from accidentally running in automated CI environments.

#### 8\. Alternative: Set Environment Variables

```bash
# For KeycloakSecurityIT tests
export KEYCLOAK_SERVER_URL=http://localhost:8080
export KEYCLOAK_REALM=test-realm
export KEYCLOAK_CLIENT_ID=test-client
export KEYCLOAK_CLIENT_SECRET=YOUR_CLIENT_SECRET

# Run security tests
mvn test -Dtest=KeycloakSecurityIT \
  -Dkeycloak.server.url=$KEYCLOAK_SERVER_URL \
  -Dkeycloak.realm=$KEYCLOAK_REALM \
  -Dkeycloak.client.id=$KEYCLOAK_CLIENT_ID \
  -Dkeycloak.client.secret=$KEYCLOAK_CLIENT_SECRET

# For manual producer tests (KeycloakProducerIT)
export KEYCLOAK_SERVER_URL=http://localhost:8080
export KEYCLOAK_REALM=master
export KEYCLOAK_USERNAME=admin
export KEYCLOAK_PASSWORD=admin

# Run manual producer tests (requires explicit flag)
mvn test -Dtest=KeycloakProducerIT \
  -Dmanual.keycloak.test=true \
  -Dkeycloak.server.url=$KEYCLOAK_SERVER_URL \
  -Dkeycloak.realm=$KEYCLOAK_REALM \
  -Dkeycloak.username=$KEYCLOAK_USERNAME \
  -Dkeycloak.password=$KEYCLOAK_PASSWORD
```

### Troubleshooting

**Tests are skipped**: - For `KeycloakSecurityIT`: Verify all four required properties are provided and Keycloak is running on the specified URL. - For `KeycloakProducerIT`: Ensure `-Dmanual.keycloak.test=true` is set along with the required Keycloak properties.

**401 Unauthorized**: Check that: - Users exist with correct passwords - Users have the required roles assigned - Client credentials are correct

**Connection refused**: Ensure Keycloak is running and accessible at the specified URL.

**Token validation errors**: Verify the realm name and client configuration match exactly.

### Setting up Permissions in Keycloak

For permissions-based authorization, you have several options to include permissions in tokens:

#### Option 1: Custom Claims Mapper

1.  In your realm, go to **Client Scopes** → **roles** → **Mappers** → **Create mapper**
    
2.  Set the following:
    
    -   Mapper Type: `User Attribute`
        
    -   Name: `permissions-mapper`
        
    -   User Attribute: `permissions`
        
    -   Token Claim Name: `permissions`
        
    -   Claim JSON Type: `JSON`
        
    -   Add to ID token: `ON`
        
    -   Add to access token: `ON`
        
    
3.  Add the `permissions` attribute to users:
    
    -   Go to **Users** → Select user → **Attributes** tab
        
    -   Add attribute: `permissions` with value like `["read:documents", "write:documents"]`
        
    

#### Option 2: Scope-based Permissions

1.  Configure client scopes:
    
    -   Go to **Client Scopes** → **Create client scope**
        
    -   Scope Name: `documents`
        
    -   Protocol: `openid-connect`
        
    
2.  Add scope to client:
    
    -   Go to **Clients** → Your client → **Client Scopes** tab
        
    -   Add the scope as **Default** or **Optional**
        
    
3.  In your application code, you can then use scopes as permissions:
    

_Java-only: programmatic security policy configuration_

```java
KeycloakSecurityPolicy policy = new KeycloakSecurityPolicy();
policy.setRequiredPermissions("documents,users,admin");
policy.setAllPermissionsRequired(false); // ANY permission
```

#### Option 3: Authorization Services (Advanced)

For complex permission models, enable Keycloak Authorization Services:

1.  Go to **Clients** → Your client → **Settings** → **Authorization Enabled**: `ON`
    
2.  Configure Resources, Scopes, and Policies in the **Authorization** tab
    
3.  Enable **Authorization** on the client
    

Note: Full Authorization Services integration requires additional setup and is more complex than the simple approaches above.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Keycloak endpoint is configured using URI syntax:

```
keycloak:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (common) | **Required** A name of your choice that identifies the endpoint. It is not sent to Keycloak. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **accessToken** (common) | An access token the admin client sends as the Bearer token of its requests, instead of signing in with username and password or with the client credentials. It is used as is and not refreshed, so the calls fail once it expires. |  | String |
| **authClient** (common) | Only the admin events made through the client with this ID (the internal ID of the client, not its client ID). Used with eventType=admin-events. |  | String |
| **authIpAddress** (common) | Only the admin events made from this IP address. Used with eventType=admin-events. |  | String |
| **authRealm** (common) | The realm the admin client signs in to. If not set, the realm option is used. Set it to sign in to one realm, such as master, and manage another. | master | String |
| **authRealmFilter** (common) | Only the admin events made by a caller signed in to the realm with this ID (the realm ID, which can differ from the realm name). Used with eventType=admin-events. |  | String |
| **authUser** (common) | Only the admin events made by the user with this user ID. Used with eventType=admin-events. |  | String |
| **client** (common) | Only the user events of the client with this client ID. Used with eventType=events. |  | String |
| **clientId** (common) | The client ID to authenticate with. With clientSecret, the admin client signs in with the client credentials grant, when neither accessToken nor username and password are set. revokeAccessToken, revokeRefreshToken, introspectToken and evaluatePermission always authenticate with clientId and clientSecret. |  | String |
| **clientSecret** (common) | The secret of the client set in clientId. |  | String |
| **dateFrom** (common) | Only the events from this date on: a date in the yyyy-MM-dd format, or, with a Keycloak server version that supports it, a time in milliseconds since the epoch. Used with both event types. |  | String |
| **dateTo** (common) | Only the events up to this date, inclusive, in the same formats as dateFrom. Used with both event types. |  | String |
| **eventType** (common) | The type of events the consumer reads: events, for user events such as LOGIN, or admin-events, for the changes made through the Admin API or the Admin Console. | events | String |
| **first** (common) | The index of the first event each poll reads. Keycloak returns the newest events first, so a value above 0 leaves out that many of the newest events. | 0 | int |
| **introspectionCacheEnabled** (common) | **Deprecated** Deprecated: not used; introspectToken does not cache its results. Caching of introspection results is set on KeycloakSecurityPolicy. Deprecation note: Not used: introspectToken does not cache. Configure caching on KeycloakSecurityPolicy. | true | boolean |
| **introspectionCacheTtl** (common) | **Deprecated** Deprecated: not used; introspectToken does not cache its results. The TTL in seconds for the introspection cache is set on KeycloakSecurityPolicy. Deprecation note: Not used: introspectToken does not cache. Configure caching on KeycloakSecurityPolicy. | 60 | long |
| **ipAddress** (common) | Only the user events from this IP address. Used with eventType=events. |  | String |
| **keycloakClient** (common) | **Autowired** An existing Keycloak admin client (org.keycloak.admin.client.Keycloak) to use. When set, the endpoint does not build its own admin client from serverUrl, authRealm and the credentials, and does not close it when it stops. revokeAccessToken, revokeRefreshToken, introspectToken and evaluatePermission still call serverUrl with clientId and clientSecret. |  | Keycloak |
| **maxResults** (common) | The number of events the first poll retrieves, and the page size of the later polls, which read every event since the previous poll. | 100 | int |
| **operation** (common) | 
The operation to perform. You can configure a default operation on the component level, or the operation as part of the endpoint. With allowOperationHeader enabled, a message header with the key CamelKeycloakOperation overrides it.

Enum values:

-   createRealm
    
-   deleteRealm
    
-   getRealm
    
-   updateRealm
    
-   createUser
    
-   deleteUser
    
-   getUser
    
-   updateUser
    
-   listUsers
    
-   searchUsers
    
-   createRole
    
-   deleteRole
    
-   getRole
    
-   updateRole
    
-   listRoles
    
-   assignRoleToUser
    
-   removeRoleFromUser
    
-   getUserRoles
    
-   createGroup
    
-   deleteGroup
    
-   getGroup
    
-   updateGroup
    
-   listGroups
    
-   addUserToGroup
    
-   removeUserFromGroup
    
-   listUserGroups
    
-   createClient
    
-   deleteClient
    
-   getClient
    
-   updateClient
    
-   listClients
    
-   resetUserPassword
    
-   createClientRole
    
-   deleteClientRole
    
-   getClientRole
    
-   updateClientRole
    
-   listClientRoles
    
-   assignClientRoleToUser
    
-   removeClientRoleFromUser
    
-   listUserSessions
    
-   logoutUser
    
-   logoutAllUsers
    
-   revokeAccessToken
    
-   revokeRefreshToken
    
-   introspectToken
    
-   pushNotBefore
    
-   createClientScope
    
-   deleteClientScope
    
-   getClientScope
    
-   updateClientScope
    
-   listClientScopes
    
-   createIdentityProvider
    
-   deleteIdentityProvider
    
-   getIdentityProvider
    
-   updateIdentityProvider
    
-   listIdentityProviders
    
-   createResource
    
-   deleteResource
    
-   getResource
    
-   updateResource
    
-   listResources
    
-   createResourcePolicy
    
-   deleteResourcePolicy
    
-   getResourcePolicy
    
-   updateResourcePolicy
    
-   listResourcePolicies
    
-   createResourcePermission
    
-   deleteResourcePermission
    
-   getResourcePermission
    
-   updateResourcePermission
    
-   listResourcePermissions
    
-   evaluatePermission
    
-   getUserAttributes
    
-   setUserAttribute
    
-   deleteUserAttribute
    
-   getUserCredentials
    
-   deleteUserCredential
    
-   sendVerifyEmail
    
-   sendPasswordResetEmail
    
-   addRequiredAction
    
-   removeRequiredAction
    
-   executeActionsEmail
    
-   getClientSecret
    
-   regenerateClientSecret
    
-   bulkCreateUsers
    
-   bulkDeleteUsers
    
-   bulkAssignRolesToUser
    
-   bulkAssignRoleToUsers
    
-   bulkUpdateUsers
    
-   createOrganization
    
-   updateOrganization
    
-   deleteOrganization
    
-   getOrganization
    
-   listOrganizations
    
-   searchOrganizations
    
-   addOrganizationMember
    
-   removeOrganizationMember
    
-   listOrganizationMembers
    
-   linkOrganizationIdentityProvider
    
-   unlinkOrganizationIdentityProvider
    
-   listOrganizationIdentityProviders
    
-   addFederatedIdentity
    
-   removeFederatedIdentity
    
-   getFederatedIdentities
    





 |  | KeycloakOperations |
| **operationTypes** (common) | Only the admin events of these operation types, as a comma-separated list of CREATE, UPDATE, DELETE and ACTION. Used with eventType=admin-events. |  | String |
| **password** (common) | The password of the user set in username. |  | String |
| **pojoRequest** (common) | Whether the create and update operations take the Keycloak representation to send, such as a UserRepresentation for createUser, from the message body; a Map or JSON text of it is converted. Otherwise they build it from headers, and the operations that need a full representation, such as updateRealm and createResource, fail. | false | boolean |
| **realm** (common) | The realm the consumer reads events from, and the realm the admin client signs in to unless authRealm is set. Most producer operations take the realm from the CamelKeycloakRealmName header instead: revokeAccessToken, revokeRefreshToken and introspectToken use this option when the header is not set, and evaluatePermission always uses it. | master | String |
| **resourcePath** (common) | Only the admin events on this resource path, such as users/\*, where \* matches any characters. Used with eventType=admin-events. |  | String |
| **serverUrl** (common) | The base URL of the Keycloak server, for example [http://localhost:8080](http://localhost:8080). Required unless keycloakClient is set. |  | String |
| **types** (common) | Only the user events of these types, as a comma-separated list such as LOGIN,LOGOUT. Used with eventType=events. |  | String |
| **user** (common) | Only the user events of the user with this user ID. Used with eventType=events. |  | String |
| **username** (common) | The username the admin client signs in with, together with password, through the admin-cli client (password grant), when accessToken is not set. evaluatePermission also uses username and password when the CamelKeycloakAccessToken header is not set. |  | String |
| **useTokenIntrospection** (common) | **Deprecated** Deprecated: not used by this endpoint. No operation of the endpoint validates tokens, and introspectToken always calls the token introspection endpoint of Keycloak. Token introspection for routes is set on KeycloakSecurityPolicy. Deprecation note: Not used by this endpoint; use KeycloakSecurityPolicy instead. | false | boolean |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds before the next poll. | 500 | long |
| **greedy** (scheduler) | If greedy is enabled, then the ScheduledPollConsumer will run immediately again, if the previous run polled 1 or more messages. | false | boolean |
| **healthCheckMaxPollDuration** (scheduler) | How long a poll may run before the health check of the consumer reports DOWN. The health check is otherwise based on the polls that are done, so it stays UP while a poll hangs, for example on a read without timeout from a connection that went silent. A poll includes routing the messages it polled, so set this above the longest poll you expect. The poll is not interrupted. The value is in millis (not affected by timeUnit). The default 0 turns this off. | 0 | long |
| **initialDelay** (scheduler) | Milliseconds before the first poll starts. | 1000 | long |
| **repeatCount** (scheduler) | Specifies a maximum limit of number of fires. So if you set it to 1, the scheduler will only fire once. If you set it to 5, it will only fire five times. A value of zero or negative means fire forever. | 0 | long |
| **runLoggingLevel** (scheduler) | 

The consumer logs a start/complete log line when it polls. This option allows you to configure the logging level for that.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | TRACE | LoggingLevel |
| **scheduledExecutorService** (scheduler) | Allows for configuring a custom/shared thread pool to use for the consumer. By default each consumer has its own single threaded thread pool. This option allows you to share a thread pool among multiple consumers. |  | ScheduledExecutorService |
| **scheduler** (scheduler) | The scheduler that fires the polls of the consumer: none (the default) uses the built-in scheduler of the consumer, spring or quartz uses the scheduler of camel-spring or camel-quartz, and a reference such as #myScheduler uses a custom org.apache.camel.spi.ScheduledPollConsumerScheduler from the registry. With a scheduler other than none, the options initialDelay, useFixedDelay, timeUnit and scheduledExecutorService may not be in use. | none | Object |
| **schedulerProperties** (scheduler) | To configure additional properties when using a custom scheduler or any of the Quartz, Spring based scheduler. This is a multi-value option with prefix: scheduler. |  | Map |
| **startScheduler** (scheduler) | Whether the scheduler should be auto started. | true | boolean |
| **timeUnit** (scheduler) | 

Time unit for initialDelay and delay options.

Enum values:

-   NANOSECONDS
    
-   MICROSECONDS
    
-   MILLISECONDS
    
-   SECONDS
    
-   MINUTES
    
-   HOURS
    
-   DAYS
    





 | MILLISECONDS | TimeUnit |
| **useFixedDelay** (scheduler) | Controls if fixed delay or fixed rate is used. See ScheduledExecutorService in JDK for details. | true | boolean |
| **allowOperationHeader** (security) | Whether the CamelKeycloakOperation header may override the configured operation. Disabled by default: the operation decides what the endpoint does with its admin client, from reading a user to deleting a realm, so a message that can set the header can run any operation that the credentials of the endpoint allow. Enable it only on routes whose input is trusted. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.keycloak.`

All 34 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **accessToken** (common) | An access token the admin client sends as the Bearer token of its requests, instead of signing in with username and password or with the client credentials. It is used as is and not refreshed, so the calls fail once it expires. |  | String |
| **authClient** (common) | Only the admin events made through the client with this ID (the internal ID of the client, not its client ID). Used with eventType=admin-events. |  | String |
| **authIpAddress** (common) | Only the admin events made from this IP address. Used with eventType=admin-events. |  | String |
| **authRealm** (common) | The realm the admin client signs in to. If not set, the realm option is used. Set it to sign in to one realm, such as master, and manage another. | master | String |
| **authRealmFilter** (common) | Only the admin events made by a caller signed in to the realm with this ID (the realm ID, which can differ from the realm name). Used with eventType=admin-events. |  | String |
| **authUser** (common) | Only the admin events made by the user with this user ID. Used with eventType=admin-events. |  | String |
| **client** (common) | Only the user events of the client with this client ID. Used with eventType=events. |  | String |
| **clientId** (common) | The client ID to authenticate with. With clientSecret, the admin client signs in with the client credentials grant, when neither accessToken nor username and password are set. revokeAccessToken, revokeRefreshToken, introspectToken and evaluatePermission always authenticate with clientId and clientSecret. |  | String |
| **clientSecret** (common) | The secret of the client set in clientId. |  | String |
| **configuration** (common) | Component configuration. |  | KeycloakConfiguration |
| **dateFrom** (common) | Only the events from this date on: a date in the yyyy-MM-dd format, or, with a Keycloak server version that supports it, a time in milliseconds since the epoch. Used with both event types. |  | String |
| **dateTo** (common) | Only the events up to this date, inclusive, in the same formats as dateFrom. Used with both event types. |  | String |
| **eventType** (common) | The type of events the consumer reads: events, for user events such as LOGIN, or admin-events, for the changes made through the Admin API or the Admin Console. | events | String |
| **first** (common) | The index of the first event each poll reads. Keycloak returns the newest events first, so a value above 0 leaves out that many of the newest events. | 0 | int |
| **introspectionCacheEnabled** (common) | **Deprecated** Deprecated: not used; introspectToken does not cache its results. Caching of introspection results is set on KeycloakSecurityPolicy. Deprecation note: Not used: introspectToken does not cache. Configure caching on KeycloakSecurityPolicy. | true | boolean |
| **introspectionCacheTtl** (common) | **Deprecated** Deprecated: not used; introspectToken does not cache its results. The TTL in seconds for the introspection cache is set on KeycloakSecurityPolicy. Deprecation note: Not used: introspectToken does not cache. Configure caching on KeycloakSecurityPolicy. | 60 | long |
| **ipAddress** (common) | Only the user events from this IP address. Used with eventType=events. |  | String |
| **keycloakClient** (common) | **Autowired** An existing Keycloak admin client (org.keycloak.admin.client.Keycloak) to use. When set, the endpoint does not build its own admin client from serverUrl, authRealm and the credentials, and does not close it when it stops. revokeAccessToken, revokeRefreshToken, introspectToken and evaluatePermission still call serverUrl with clientId and clientSecret. |  | Keycloak |
| **maxResults** (common) | The number of events the first poll retrieves, and the page size of the later polls, which read every event since the previous poll. | 100 | int |
| **operation** (common) | 
The operation to perform. You can configure a default operation on the component level, or the operation as part of the endpoint. With allowOperationHeader enabled, a message header with the key CamelKeycloakOperation overrides it.

Enum values:

-   createRealm
    
-   deleteRealm
    
-   getRealm
    
-   updateRealm
    
-   createUser
    
-   deleteUser
    
-   getUser
    
-   updateUser
    
-   listUsers
    
-   searchUsers
    
-   createRole
    
-   deleteRole
    
-   getRole
    
-   updateRole
    
-   listRoles
    
-   assignRoleToUser
    
-   removeRoleFromUser
    
-   getUserRoles
    
-   createGroup
    
-   deleteGroup
    
-   getGroup
    
-   updateGroup
    
-   listGroups
    
-   addUserToGroup
    
-   removeUserFromGroup
    
-   listUserGroups
    
-   createClient
    
-   deleteClient
    
-   getClient
    
-   updateClient
    
-   listClients
    
-   resetUserPassword
    
-   createClientRole
    
-   deleteClientRole
    
-   getClientRole
    
-   updateClientRole
    
-   listClientRoles
    
-   assignClientRoleToUser
    
-   removeClientRoleFromUser
    
-   listUserSessions
    
-   logoutUser
    
-   logoutAllUsers
    
-   revokeAccessToken
    
-   revokeRefreshToken
    
-   introspectToken
    
-   pushNotBefore
    
-   createClientScope
    
-   deleteClientScope
    
-   getClientScope
    
-   updateClientScope
    
-   listClientScopes
    
-   createIdentityProvider
    
-   deleteIdentityProvider
    
-   getIdentityProvider
    
-   updateIdentityProvider
    
-   listIdentityProviders
    
-   createResource
    
-   deleteResource
    
-   getResource
    
-   updateResource
    
-   listResources
    
-   createResourcePolicy
    
-   deleteResourcePolicy
    
-   getResourcePolicy
    
-   updateResourcePolicy
    
-   listResourcePolicies
    
-   createResourcePermission
    
-   deleteResourcePermission
    
-   getResourcePermission
    
-   updateResourcePermission
    
-   listResourcePermissions
    
-   evaluatePermission
    
-   getUserAttributes
    
-   setUserAttribute
    
-   deleteUserAttribute
    
-   getUserCredentials
    
-   deleteUserCredential
    
-   sendVerifyEmail
    
-   sendPasswordResetEmail
    
-   addRequiredAction
    
-   removeRequiredAction
    
-   executeActionsEmail
    
-   getClientSecret
    
-   regenerateClientSecret
    
-   bulkCreateUsers
    
-   bulkDeleteUsers
    
-   bulkAssignRolesToUser
    
-   bulkAssignRoleToUsers
    
-   bulkUpdateUsers
    
-   createOrganization
    
-   updateOrganization
    
-   deleteOrganization
    
-   getOrganization
    
-   listOrganizations
    
-   searchOrganizations
    
-   addOrganizationMember
    
-   removeOrganizationMember
    
-   listOrganizationMembers
    
-   linkOrganizationIdentityProvider
    
-   unlinkOrganizationIdentityProvider
    
-   listOrganizationIdentityProviders
    
-   addFederatedIdentity
    
-   removeFederatedIdentity
    
-   getFederatedIdentities
    





 |  | KeycloakOperations |
| **operationTypes** (common) | Only the admin events of these operation types, as a comma-separated list of CREATE, UPDATE, DELETE and ACTION. Used with eventType=admin-events. |  | String |
| **password** (common) | The password of the user set in username. |  | String |
| **pojoRequest** (common) | Whether the create and update operations take the Keycloak representation to send, such as a UserRepresentation for createUser, from the message body; a Map or JSON text of it is converted. Otherwise they build it from headers, and the operations that need a full representation, such as updateRealm and createResource, fail. | false | boolean |
| **realm** (common) | The realm the consumer reads events from, and the realm the admin client signs in to unless authRealm is set. Most producer operations take the realm from the CamelKeycloakRealmName header instead: revokeAccessToken, revokeRefreshToken and introspectToken use this option when the header is not set, and evaluatePermission always uses it. | master | String |
| **resourcePath** (common) | Only the admin events on this resource path, such as users/\*, where \* matches any characters. Used with eventType=admin-events. |  | String |
| **serverUrl** (common) | The base URL of the Keycloak server, for example [http://localhost:8080](http://localhost:8080). Required unless keycloakClient is set. |  | String |
| **types** (common) | Only the user events of these types, as a comma-separated list such as LOGIN,LOGOUT. Used with eventType=events. |  | String |
| **user** (common) | Only the user events of the user with this user ID. Used with eventType=events. |  | String |
| **username** (common) | The username the admin client signs in with, together with password, through the admin-cli client (password grant), when accessToken is not set. evaluatePermission also uses username and password when the CamelKeycloakAccessToken header is not set. |  | String |
| **useTokenIntrospection** (common) | **Deprecated** Deprecated: not used by this endpoint. No operation of the endpoint validates tokens, and introspectToken always calls the token introspection endpoint of Keycloak. Token introspection for routes is set on KeycloakSecurityPolicy. Deprecation note: Not used by this endpoint; use KeycloakSecurityPolicy instead. | false | boolean |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **allowOperationHeader** (security) | Whether the CamelKeycloakOperation header may override the configured operation. Disabled by default: the operation decides what the endpoint does with its admin client, from reading a user to deleting a realm, so a message that can set the header can run any operation that the credentials of the endpoint allow. Enable it only on routes whose input is trusted. | false | boolean |

## Message Headers

The Keycloak component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelKeycloakOperation** (common) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#OPERATION) | 
The operation to perform, in place of the operation of the endpoint. Ignored unless the endpoint sets allowOperationHeader=true, because the operation decides what the endpoint does with its admin client, such as deleting a realm.

Enum values:

-   createRealm
    
-   deleteRealm
    
-   getRealm
    
-   updateRealm
    
-   createUser
    
-   deleteUser
    
-   getUser
    
-   updateUser
    
-   listUsers
    
-   searchUsers
    
-   createRole
    
-   deleteRole
    
-   getRole
    
-   updateRole
    
-   listRoles
    
-   assignRoleToUser
    
-   removeRoleFromUser
    
-   getUserRoles
    
-   createGroup
    
-   deleteGroup
    
-   getGroup
    
-   updateGroup
    
-   listGroups
    
-   addUserToGroup
    
-   removeUserFromGroup
    
-   listUserGroups
    
-   createClient
    
-   deleteClient
    
-   getClient
    
-   updateClient
    
-   listClients
    
-   resetUserPassword
    
-   createClientRole
    
-   deleteClientRole
    
-   getClientRole
    
-   updateClientRole
    
-   listClientRoles
    
-   assignClientRoleToUser
    
-   removeClientRoleFromUser
    
-   listUserSessions
    
-   logoutUser
    
-   logoutAllUsers
    
-   revokeAccessToken
    
-   revokeRefreshToken
    
-   introspectToken
    
-   pushNotBefore
    
-   createClientScope
    
-   deleteClientScope
    
-   getClientScope
    
-   updateClientScope
    
-   listClientScopes
    
-   createIdentityProvider
    
-   deleteIdentityProvider
    
-   getIdentityProvider
    
-   updateIdentityProvider
    
-   listIdentityProviders
    
-   createResource
    
-   deleteResource
    
-   getResource
    
-   updateResource
    
-   listResources
    
-   createResourcePolicy
    
-   deleteResourcePolicy
    
-   getResourcePolicy
    
-   updateResourcePolicy
    
-   listResourcePolicies
    
-   createResourcePermission
    
-   deleteResourcePermission
    
-   getResourcePermission
    
-   updateResourcePermission
    
-   listResourcePermissions
    
-   evaluatePermission
    
-   getUserAttributes
    
-   setUserAttribute
    
-   deleteUserAttribute
    
-   getUserCredentials
    
-   deleteUserCredential
    
-   sendVerifyEmail
    
-   sendPasswordResetEmail
    
-   addRequiredAction
    
-   removeRequiredAction
    
-   executeActionsEmail
    
-   getClientSecret
    
-   regenerateClientSecret
    
-   bulkCreateUsers
    
-   bulkDeleteUsers
    
-   bulkAssignRolesToUser
    
-   bulkAssignRoleToUsers
    
-   bulkUpdateUsers
    
-   createOrganization
    
-   updateOrganization
    
-   deleteOrganization
    
-   getOrganization
    
-   listOrganizations
    
-   searchOrganizations
    
-   addOrganizationMember
    
-   removeOrganizationMember
    
-   listOrganizationMembers
    
-   linkOrganizationIdentityProvider
    
-   unlinkOrganizationIdentityProvider
    
-   listOrganizationIdentityProviders
    
-   addFederatedIdentity
    
-   removeFederatedIdentity
    
-   getFederatedIdentities
    





 |  | KeycloakOperations |
| **CamelKeycloakRealmName** (common) Constant: [`REALM_NAME`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#REALM_NAME) | The name of the realm. Most producer operations require it, and createRealm names the new realm with it; revokeAccessToken, revokeRefreshToken and introspectToken use the realm option when it is not set. The consumer sets it to the realm of the event. |  | String |
| **CamelKeycloakUserId** (common) Constant: [`USER_ID`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#USER_ID) | The user ID. |  | String |
| **CamelKeycloakUsername** (common) Constant: [`USERNAME`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#USERNAME) | The username. |  | String |
| **CamelKeycloakUserEmail** (common) Constant: [`USER_EMAIL`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#USER_EMAIL) | The user email. |  | String |
| **CamelKeycloakUserFirstName** (common) Constant: [`USER_FIRST_NAME`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#USER_FIRST_NAME) | The user first name. |  | String |
| **CamelKeycloakUserLastName** (common) Constant: [`USER_LAST_NAME`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#USER_LAST_NAME) | The user last name. |  | String |
| **CamelKeycloakRoleId** (common) Constant: [`ROLE_ID`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ROLE_ID) | **Deprecated** The role ID. Deprecation note: Never read by the component: the role operations address a role by its name (CamelKeycloakRoleName). |  | String |
| **CamelKeycloakRoleName** (common) Constant: [`ROLE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ROLE_NAME) | The role name. |  | String |
| **CamelKeycloakRoleDescription** (common) Constant: [`ROLE_DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ROLE_DESCRIPTION) | The role description. |  | String |
| **CamelKeycloakGroupId** (common) Constant: [`GROUP_ID`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#GROUP_ID) | The group ID. |  | String |
| **CamelKeycloakGroupName** (common) Constant: [`GROUP_NAME`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#GROUP_NAME) | The group name. |  | String |
| **CamelKeycloakClientId** (common) Constant: [`CLIENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#CLIENT_ID) | The client ID of the client that createClient creates. Also required by executeActionsEmail when a redirect URI is provided. |  | String |
| **CamelKeycloakClientUuid** (common) Constant: [`CLIENT_UUID`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#CLIENT_UUID) | The internal ID (a UUID) of the client, which the client, client role, client secret and authorization operations use to address the client. |  | String |
| **CamelKeycloakUserPassword** (common) Constant: [`USER_PASSWORD`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#USER_PASSWORD) | The user password. |  | String |
| **CamelKeycloakPasswordTemporary** (common) Constant: [`PASSWORD_TEMPORARY`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#PASSWORD_TEMPORARY) | Whether the password that resetUserPassword sets is temporary, so that the user must change it at the next login. Default false. |  | Boolean |
| **CamelKeycloakSearchQuery** (common) Constant: [`SEARCH_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#SEARCH_QUERY) | The text that searchUsers looks for in the username, first name, last name and email of the users. If not set, searchUsers lists all users. |  | String |
| **CamelKeycloakMaxResults** (common) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#MAX_RESULTS) | The maximum number of results of searchUsers, listOrganizations, searchOrganizations and listOrganizationMembers. searchUsers uses it only together with CamelKeycloakFirstResult. |  | Integer |
| **CamelKeycloakFirstResult** (common) Constant: [`FIRST_RESULT`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#FIRST_RESULT) | The index of the first result of searchUsers, listOrganizations, searchOrganizations and listOrganizationMembers. searchUsers uses it only together with CamelKeycloakMaxResults. |  | Integer |
| **CamelKeycloakClientScopeId** (common) Constant: [`CLIENT_SCOPE_ID`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#CLIENT_SCOPE_ID) | The client scope ID. |  | String |
| **CamelKeycloakClientScopeName** (common) Constant: [`CLIENT_SCOPE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#CLIENT_SCOPE_NAME) | The client scope name. |  | String |
| **CamelKeycloakEventType** (common) Constant: [`EVENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#EVENT_TYPE) | Set by the consumer: event for a user event, or admin-event for an admin event. |  | String |
| **CamelKeycloakEventId** (common) Constant: [`EVENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#EVENT_ID) | Set by the consumer to the time of the event, in milliseconds since the epoch. |  | Long |
| **CamelKeycloakIdpAlias** (common) Constant: [`IDP_ALIAS`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#IDP_ALIAS) | The identity provider alias. |  | String |
| **CamelKeycloakIdpId** (common) Constant: [`IDP_ID`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#IDP_ID) | **Deprecated** The identity provider ID. Deprecation note: Never read by the component: the identity provider operations address a provider by its alias (CamelKeycloakIdpAlias). |  | String |
| **CamelKeycloakResourceId** (common) Constant: [`RESOURCE_ID`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#RESOURCE_ID) | The resource ID. |  | String |
| **CamelKeycloakResourceName** (common) Constant: [`RESOURCE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#RESOURCE_NAME) | **Deprecated** The resource name. Deprecation note: Never read by the component: createResource and updateResource take a ResourceRepresentation as the POJO request body. |  | String |
| **CamelKeycloakResourceType** (common) Constant: [`RESOURCE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#RESOURCE_TYPE) | **Deprecated** The resource type. Deprecation note: Never read by the component: createResource and updateResource take a ResourceRepresentation as the POJO request body. |  | String |
| **CamelKeycloakResourceUri** (common) Constant: [`RESOURCE_URI`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#RESOURCE_URI) | **Deprecated** The resource URI. Deprecation note: Never read by the component: createResource and updateResource take a ResourceRepresentation as the POJO request body. |  | String |
| **CamelKeycloakPolicyId** (common) Constant: [`POLICY_ID`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#POLICY_ID) | The policy ID. |  | String |
| **CamelKeycloakPolicyName** (common) Constant: [`POLICY_NAME`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#POLICY_NAME) | **Deprecated** The policy name. Deprecation note: Never read by the component: the resource policy operations take a PolicyRepresentation as the POJO request body. |  | String |
| **CamelKeycloakPolicyType** (common) Constant: [`POLICY_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#POLICY_TYPE) | **Deprecated** The policy type. Deprecation note: Never read by the component: the resource policy operations take a PolicyRepresentation as the POJO request body. |  | String |
| **CamelKeycloakPermissionId** (common) Constant: [`PERMISSION_ID`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#PERMISSION_ID) | The permission ID. |  | String |
| **CamelKeycloakPermissionName** (common) Constant: [`PERMISSION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#PERMISSION_NAME) | **Deprecated** The permission name. Deprecation note: Never read by the component: createResourcePermission takes a ResourcePermissionRepresentation as the POJO request body, and the other permission operations identify the permission with CamelKeycloakPermissionId. |  | String |
| **CamelKeycloakScopeName** (common) Constant: [`SCOPE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#SCOPE_NAME) | **Deprecated** The scope name. Deprecation note: Never read by the component: there are no authorization-scope operations, and the client scope operations use CamelKeycloakClientScopeName. |  | String |
| **CamelKeycloakAttributeName** (common) Constant: [`ATTRIBUTE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ATTRIBUTE_NAME) | The user attribute name. |  | String |
| **CamelKeycloakAttributeValue** (common) Constant: [`ATTRIBUTE_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ATTRIBUTE_VALUE) | The user attribute value. |  | String |
| **CamelKeycloakCredentialId** (common) Constant: [`CREDENTIAL_ID`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#CREDENTIAL_ID) | The credential ID. |  | String |
| **CamelKeycloakCredentialType** (common) Constant: [`CREDENTIAL_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#CREDENTIAL_TYPE) | **Deprecated** The credential type. Deprecation note: Never read by the component: no credential operation takes a CredentialRepresentation request body. deleteUserCredential uses CamelKeycloakCredentialId, and resetUserPassword builds a password credential from CamelKeycloakUserPassword. |  | String |
| **CamelKeycloakRequiredAction** (common) Constant: [`REQUIRED_ACTION`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#REQUIRED_ACTION) | The required action, such as UPDATE\_PASSWORD or VERIFY\_EMAIL, that addRequiredAction adds to the user or removeRequiredAction removes from the user. |  | String |
| **CamelKeycloakActions** (common) Constant: [`ACTIONS`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ACTIONS) | The required actions, such as UPDATE\_PASSWORD, that executeActionsEmail asks the user by email to perform. |  | List |
| **CamelKeycloakRedirectUri** (common) Constant: [`REDIRECT_URI`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#REDIRECT_URI) | The redirect URI. |  | String |
| **CamelKeycloakLifespan** (common) Constant: [`LIFESPAN`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#LIFESPAN) | The lifespan in seconds. |  | Integer |
| **CamelKeycloakUsers** (common) Constant: [`USERS`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#USERS) | The users that bulkCreateUsers creates or bulkUpdateUsers updates, as UserRepresentation, Map or JSON text. If not set, a List body is used. |  | List |
| **CamelKeycloakUserIds** (common) Constant: [`USER_IDS`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#USER_IDS) | The IDs of the users for bulkDeleteUsers and bulkAssignRoleToUsers. If not set, CamelKeycloakUsernames is used, and then a List body. |  | List |
| **CamelKeycloakUsernames** (common) Constant: [`USERNAMES`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#USERNAMES) | The usernames of the users for bulkDeleteUsers and bulkAssignRoleToUsers, used when CamelKeycloakUserIds is not set. |  | List |
| **CamelKeycloakRoleNames** (common) Constant: [`ROLE_NAMES`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ROLE_NAMES) | The names of the realm roles that bulkAssignRolesToUser assigns to the user. If not set, a List body is used. |  | List |
| **CamelKeycloakContinueOnError** (common) Constant: [`CONTINUE_ON_ERROR`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#CONTINUE_ON_ERROR) | Whether a bulk operation goes on with the next element when one fails, and lists the failure in its result, instead of failing. Default false. |  | Boolean |
| **CamelKeycloakBatchSize** (common) Constant: [`BATCH_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#BATCH_SIZE) | **Deprecated** Batch size for bulk operations. Deprecation note: Never read by the component: the bulk operations send every element of the list one by one, with no batching. |  | Integer |
| **CamelKeycloakAccessToken** (common) Constant: [`ACCESS_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ACCESS_TOKEN) | The access token of the caller whose permissions evaluatePermission evaluates. If not set, evaluatePermission signs in with the username and password options, or else with the client credentials. |  | String |
| **CamelKeycloakToken** (common) Constant: [`TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#TOKEN) | The token that revokeAccessToken, revokeRefreshToken or introspectToken works on. If not set, the body is used. |  | String |
| **CamelKeycloakTokenTypeHint** (common) Constant: [`TOKEN_TYPE_HINT`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#TOKEN_TYPE_HINT) | The token\_type\_hint that revokeAccessToken and revokeRefreshToken send, access\_token or refresh\_token. If not set, the type of the operation is sent. |  | String |
| **CamelKeycloakPermissionResourceNames** (common) Constant: [`PERMISSION_RESOURCE_NAMES`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#PERMISSION_RESOURCE_NAMES) | Comma-separated list of the resource names or IDs that evaluatePermission requests permissions for, each with the scopes of CamelKeycloakPermissionScopes when set. |  | String |
| **CamelKeycloakPermissionScopes** (common) Constant: [`PERMISSION_SCOPES`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#PERMISSION_SCOPES) | Comma-separated list of the scopes that evaluatePermission requests permissions for. |  | String |
| **CamelKeycloakSubjectToken** (common) Constant: [`SUBJECT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#SUBJECT_TOKEN) | A token of the user on whose behalf evaluatePermission evaluates the permissions, sent as the subject token of the authorization request. |  | String |
| **CamelKeycloakPermissionAudience** (common) Constant: [`PERMISSION_AUDIENCE`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#PERMISSION_AUDIENCE) | The client ID of the resource server whose permissions evaluatePermission evaluates, sent as the audience of the authorization request. |  | String |
| **CamelKeycloakPermissionsOnly** (common) Constant: [`PERMISSIONS_ONLY`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#PERMISSIONS_ONLY) | Whether evaluatePermission returns only the granted permissions, instead of obtaining a requesting party token (RPT) that holds them. Default false. |  | Boolean |
| **CamelKeycloakOrganizationId** (common) Constant: [`ORGANIZATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ORGANIZATION_ID) | The organization ID. |  | String |
| **CamelKeycloakOrganizationName** (common) Constant: [`ORGANIZATION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ORGANIZATION_NAME) | The organization name. |  | String |
| **CamelKeycloakOrganizationAlias** (common) Constant: [`ORGANIZATION_ALIAS`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ORGANIZATION_ALIAS) | The organization alias. |  | String |
| **CamelKeycloakOrganizationDescription** (common) Constant: [`ORGANIZATION_DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ORGANIZATION_DESCRIPTION) | The organization description. |  | String |
| **CamelKeycloakOrganizationRedirectUrl** (common) Constant: [`ORGANIZATION_REDIRECT_URL`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ORGANIZATION_REDIRECT_URL) | The organization redirect URL. |  | String |
| **CamelKeycloakOrganizationDomain** (common) Constant: [`ORGANIZATION_DOMAIN`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ORGANIZATION_DOMAIN) | The domain name that createOrganization adds to the new organization. |  | String |
| **CamelKeycloakOrganizationSearch** (common) Constant: [`ORGANIZATION_SEARCH`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#ORGANIZATION_SEARCH) | The text that searchOrganizations looks for in the name and domains of the organizations. |  | String |
| **CamelKeycloakIdentityProvider** (common) Constant: [`IDENTITY_PROVIDER`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#IDENTITY_PROVIDER) | The identity provider alias for a federated identity link. |  | String |
| **CamelKeycloakFederatedUserId** (common) Constant: [`FEDERATED_USER_ID`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#FEDERATED_USER_ID) | The user id at the external identity provider. |  | String |
| **CamelKeycloakFederatedUsername** (common) Constant: [`FEDERATED_USERNAME`](https://javadoc.io/doc/org.apache.camel/camel-keycloak/latest/org/apache/camel/component/keycloak/KeycloakConstants.html#FEDERATED_USERNAME) | The username at the external identity provider. |  | String |

## Message Body

The message body at each side of the Keycloak component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`org.keycloak.representations.idm.EventRepresentation`) | 
One message per event: the EventRepresentation of a user event such as a login, or the AdminEventRepresentation with eventType=admin-events. The CamelKeycloakEventType header says event or admin-event.

-   With `eventType=admin-events`: `pojo` (`org.keycloak.representations.idm.AdminEventRepresentation`)
    





 |
| **Producer input** | `any` | 

Mostly not read: the operations take their input from headers, such as CamelKeycloakRealmName and CamelKeycloakUserId. With pojoRequest=true the create and update operations take the Keycloak representation, such as a UserRepresentation for createUser, or a Map or JSON text of it; a body that does not convert fails. The bulk operations take a List when the header is not set: of UserRepresentation (or a Map or JSON text of it) for bulkCreateUsers and bulkUpdateUsers, of String ids or role names for the others. introspectToken, revokeAccessToken and revokeRefreshToken take the token as text when the CamelKeycloakToken header is not set.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `unknown` | Depends on the operation, which the CamelKeycloakOperation header can set with allowOperationHeader=true: get gives the Keycloak representation, such as a UserRepresentation, and list and search a List of them. Most create operations, deleteUser and some organization operations give the closed JAX-RS Response, whose status and Location header (the URL of the created resource) can be read; a status other than 2xx fails with a WebApplicationException. The others give a confirmation text such as Realm deleted successfully. The bulk operations give a Map with total, success, failed and results.

-   With `operation=createRealm`: `text` (`java.lang.String`)
    
-   With `operation=deleteRealm`: `text` (`java.lang.String`)
    
-   With `operation=getRealm`: `pojo` (`org.keycloak.representations.idm.RealmRepresentation`)
    
-   With `operation=updateRealm`: `text` (`java.lang.String`)
    
-   With `operation=createUser`: `pojo` (`jakarta.ws.rs.core.Response`)
    
-   With `operation=deleteUser`: `pojo` (`jakarta.ws.rs.core.Response`)
    
-   With `operation=getUser`: `pojo` (`org.keycloak.representations.idm.UserRepresentation`)
    
-   With `operation=updateUser`: `text` (`java.lang.String`)
    
-   With `operation=listUsers`: `list` (`java.util.List<org.keycloak.representations.idm.UserRepresentation>`)
    
-   With `operation=searchUsers`: `list` (`java.util.List<org.keycloak.representations.idm.UserRepresentation>`)
    
-   With `operation=createRole`: `text` (`java.lang.String`)
    
-   With `operation=deleteRole`: `text` (`java.lang.String`)
    
-   With `operation=getRole`: `pojo` (`org.keycloak.representations.idm.RoleRepresentation`)
    
-   With `operation=updateRole`: `text` (`java.lang.String`)
    
-   With `operation=listRoles`: `list` (`java.util.List<org.keycloak.representations.idm.RoleRepresentation>`)
    
-   With `operation=assignRoleToUser`: `text` (`java.lang.String`)
    
-   With `operation=removeRoleFromUser`: `text` (`java.lang.String`)
    
-   With `operation=getUserRoles`: `list` (`java.util.List<org.keycloak.representations.idm.RoleRepresentation>`)
    
-   With `operation=createGroup`: `pojo` (`jakarta.ws.rs.core.Response`)
    
-   With `operation=deleteGroup`: `text` (`java.lang.String`)
    
-   With `operation=getGroup`: `pojo` (`org.keycloak.representations.idm.GroupRepresentation`)
    
-   With `operation=updateGroup`: `text` (`java.lang.String`)
    
-   With `operation=listGroups`: `list` (`java.util.List<org.keycloak.representations.idm.GroupRepresentation>`)
    
-   With `operation=addUserToGroup`: `text` (`java.lang.String`)
    
-   With `operation=removeUserFromGroup`: `text` (`java.lang.String`)
    
-   With `operation=listUserGroups`: `list` (`java.util.List<org.keycloak.representations.idm.GroupRepresentation>`)
    
-   With `operation=createClient`: `pojo` (`jakarta.ws.rs.core.Response`)
    
-   With `operation=deleteClient`: `text` (`java.lang.String`)
    
-   With `operation=getClient`: `pojo` (`org.keycloak.representations.idm.ClientRepresentation`)
    
-   With `operation=updateClient`: `text` (`java.lang.String`)
    
-   With `operation=listClients`: `list` (`java.util.List<org.keycloak.representations.idm.ClientRepresentation>`)
    
-   With `operation=resetUserPassword`: `text` (`java.lang.String`)
    
-   With `operation=createClientRole`: `text` (`java.lang.String`)
    
-   With `operation=deleteClientRole`: `text` (`java.lang.String`)
    
-   With `operation=getClientRole`: `pojo` (`org.keycloak.representations.idm.RoleRepresentation`)
    
-   With `operation=updateClientRole`: `text` (`java.lang.String`)
    
-   With `operation=listClientRoles`: `list` (`java.util.List<org.keycloak.representations.idm.RoleRepresentation>`)
    
-   With `operation=assignClientRoleToUser`: `text` (`java.lang.String`)
    
-   With `operation=removeClientRoleFromUser`: `text` (`java.lang.String`)
    
-   With `operation=listUserSessions`: `list` (`java.util.List<org.keycloak.representations.idm.UserSessionRepresentation>`)
    
-   With `operation=logoutUser`: `text` (`java.lang.String`)
    
-   With `operation=logoutAllUsers`: `text` (`java.lang.String`)
    
-   With `operation=revokeAccessToken`: `text` (`java.lang.String`)
    
-   With `operation=revokeRefreshToken`: `text` (`java.lang.String`)
    
-   With `operation=introspectToken`: `map` (`java.util.Map<java.lang.String, java.lang.Object>`)
    
-   With `operation=pushNotBefore`: `text` (`java.lang.String`)
    
-   With `operation=createClientScope`: `pojo` (`jakarta.ws.rs.core.Response`)
    
-   With `operation=deleteClientScope`: `text` (`java.lang.String`)
    
-   With `operation=getClientScope`: `pojo` (`org.keycloak.representations.idm.ClientScopeRepresentation`)
    
-   With `operation=updateClientScope`: `text` (`java.lang.String`)
    
-   With `operation=listClientScopes`: `list` (`java.util.List<org.keycloak.representations.idm.ClientScopeRepresentation>`)
    
-   With `operation=createIdentityProvider`: `pojo` (`jakarta.ws.rs.core.Response`)
    
-   With `operation=deleteIdentityProvider`: `text` (`java.lang.String`)
    
-   With `operation=getIdentityProvider`: `pojo` (`org.keycloak.representations.idm.IdentityProviderRepresentation`)
    
-   With `operation=updateIdentityProvider`: `text` (`java.lang.String`)
    
-   With `operation=listIdentityProviders`: `list` (`java.util.List<org.keycloak.representations.idm.IdentityProviderRepresentation>`)
    
-   With `operation=createResource`: `pojo` (`jakarta.ws.rs.core.Response`)
    
-   With `operation=deleteResource`: `text` (`java.lang.String`)
    
-   With `operation=getResource`: `pojo` (`org.keycloak.representations.idm.authorization.ResourceRepresentation`)
    
-   With `operation=updateResource`: `text` (`java.lang.String`)
    
-   With `operation=listResources`: `list` (`java.util.List<org.keycloak.representations.idm.authorization.ResourceRepresentation>`)
    
-   With `operation=createResourcePolicy`: `pojo` (`jakarta.ws.rs.core.Response`)
    
-   With `operation=deleteResourcePolicy`: `text` (`java.lang.String`)
    
-   With `operation=getResourcePolicy`: `pojo` (`org.keycloak.representations.idm.authorization.PolicyRepresentation`)
    
-   With `operation=updateResourcePolicy`: `text` (`java.lang.String`)
    
-   With `operation=listResourcePolicies`: `list` (`java.util.List<org.keycloak.representations.idm.authorization.PolicyRepresentation>`)
    
-   With `operation=createResourcePermission`: `pojo` (`jakarta.ws.rs.core.Response`)
    
-   With `operation=deleteResourcePermission`: `text` (`java.lang.String`)
    
-   With `operation=getResourcePermission`: `pojo` (`org.keycloak.representations.idm.authorization.PolicyRepresentation`)
    
-   With `operation=updateResourcePermission`: `text` (`java.lang.String`)
    
-   With `operation=listResourcePermissions`: `list` (`java.util.List<org.keycloak.representations.idm.authorization.PolicyRepresentation>`)
    
-   With `operation=evaluatePermission`: `map` (`java.util.Map<java.lang.String, java.lang.Object>`)
    
-   With `operation=getUserAttributes`: `map` (`java.util.Map<java.lang.String, java.util.List<java.lang.String>>`)
    
-   With `operation=setUserAttribute`: `text` (`java.lang.String`)
    
-   With `operation=deleteUserAttribute`: `text` (`java.lang.String`)
    
-   With `operation=getUserCredentials`: `list` (`java.util.List<org.keycloak.representations.idm.CredentialRepresentation>`)
    
-   With `operation=deleteUserCredential`: `text` (`java.lang.String`)
    
-   With `operation=sendVerifyEmail`: `text` (`java.lang.String`)
    
-   With `operation=sendPasswordResetEmail`: `text` (`java.lang.String`)
    
-   With `operation=addRequiredAction`: `text` (`java.lang.String`)
    
-   With `operation=removeRequiredAction`: `text` (`java.lang.String`)
    
-   With `operation=executeActionsEmail`: `text` (`java.lang.String`)
    
-   With `operation=getClientSecret`: `pojo` (`org.keycloak.representations.idm.CredentialRepresentation`)
    
-   With `operation=regenerateClientSecret`: `pojo` (`org.keycloak.representations.idm.CredentialRepresentation`)
    
-   With `operation=bulkCreateUsers`: `map` (`java.util.Map<java.lang.String, java.lang.Object>`)
    
-   With `operation=bulkDeleteUsers`: `map` (`java.util.Map<java.lang.String, java.lang.Object>`)
    
-   With `operation=bulkAssignRolesToUser`: `map` (`java.util.Map<java.lang.String, java.lang.Object>`)
    
-   With `operation=bulkAssignRoleToUsers`: `map` (`java.util.Map<java.lang.String, java.lang.Object>`)
    
-   With `operation=bulkUpdateUsers`: `map` (`java.util.Map<java.lang.String, java.lang.Object>`)
    
-   With `operation=createOrganization`: `pojo` (`jakarta.ws.rs.core.Response`)
    
-   With `operation=updateOrganization`: `pojo` (`jakarta.ws.rs.core.Response`)
    
-   With `operation=deleteOrganization`: `text` (`java.lang.String`)
    
-   With `operation=getOrganization`: `pojo` (`org.keycloak.representations.idm.OrganizationRepresentation`)
    
-   With `operation=listOrganizations`: `list` (`java.util.List<org.keycloak.representations.idm.OrganizationRepresentation>`)
    
-   With `operation=searchOrganizations`: `list` (`java.util.List<org.keycloak.representations.idm.OrganizationRepresentation>`)
    
-   With `operation=addOrganizationMember`: `pojo` (`jakarta.ws.rs.core.Response`)
    
-   With `operation=removeOrganizationMember`: `text` (`java.lang.String`)
    
-   With `operation=listOrganizationMembers`: `list` (`java.util.List<org.keycloak.representations.idm.MemberRepresentation>`)
    
-   With `operation=linkOrganizationIdentityProvider`: `pojo` (`jakarta.ws.rs.core.Response`)
    
-   With `operation=unlinkOrganizationIdentityProvider`: `text` (`java.lang.String`)
    
-   With `operation=listOrganizationIdentityProviders`: `list` (`java.util.List<org.keycloak.representations.idm.IdentityProviderRepresentation>`)
    
-   With `operation=addFederatedIdentity`: `text` (`java.lang.String`)
    
-   With `operation=removeFederatedIdentity`: `text` (`java.lang.String`)
    
-   With `operation=getFederatedIdentities`: `list` (`java.util.List<org.keycloak.representations.idm.FederatedIdentityRepresentation>`)
    

Not known when `allowOperationHeader` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).