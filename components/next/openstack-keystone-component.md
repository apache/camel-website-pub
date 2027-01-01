# OpenStack Keystone

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

> **Warning**
> **Deprecated:** This openstack-keystone is deprecated and may be removed in a future release.

The Openstack Keystone component allows messages to be sent to an OpenStack identity services.

> **Note**
> The openstack-keystone component supports only Identity API v3

-   **Category**: Container
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, deprecated, since Camel 2.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/openstack.md), [Quarkus](../../camel-quarkus/next/reference/extensions/openstack.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-openstack</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-openstack-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-openstack</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-openstack` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

```
openstack-keystone://hosturl[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (9) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (10) | [Message Body](#_generated_body)

## Usage

You can use the following settings for each subsystem:

### Domains

#### Operations you can perform with the Domain producer

 
| Operation | Description |
| --- | --- |
| `create` | Create a new domain. |
| `get` | Get the domain. |
| `getAll` | Get all domains. |
| `update` | Update the domain. |
| `delete` | Delete the domain. |

If you need more precise domain settings, you can create a new object of the type `org.openstack4j.model.identity.v3.Domain` and send in the message body.

### Groups

#### Operations you can perform with the Group producer

 
| Operation | Description |
| --- | --- |
| `create` | Create a new group. |
| `get` | Get the group. |
| `getAll` | Get all groups. |
| `update` | Update the group. |
| `delete` | Delete the group. |
| `addUserToGroup` | Add the user to the group. |
| `checkUserGroup` | Check whether is the user in the group. |
| `removeUserFromGroup` | Remove the user from the group. |

If you need more precise group settings, you can create a new object of the type `org.openstack4j.model.identity.v3.Group` and send in the message body.

### Projects

#### Operations you can perform with the Project producer

 
| Operation | Description |
| --- | --- |
| `create` | Create a new project. |
| `get` | Get the project. |
| `getAll` | Get all projects. |
| `update` | Update the project. |
| `delete` | Delete the project. |

If you need more precise project settings, you can create a new object of the type `org.openstack4j.model.identity.v3.Project` and send in the message body.

### Regions

#### Operations you can perform with the Region producer

 
| Operation | Description |
| --- | --- |
| `create` | Create new region. |
| `get` | Get the region. |
| `getAll` | Get all regions. |
| `update` | Update the region. |
| `delete` | Delete the region. |

If you need more precise region settings, you can create a new object of the type `org.openstack4j.model.identity.v3.Region` and send in the message body.

### Users

#### Operations you can perform with the User producer

 
| Operation | Description |
| --- | --- |
| `create` | Create new user. |
| `get` | Get the user. |
| `getAll` | Get all users. |
| `update` | Update the user. |
| `delete` | Delete the user. |

If you need more precise user settings, you can create a new object of the type `org.openstack4j.model.identity.v3.User` and send in the message body.

### Example

The following route lists the projects. The endpoint is the address of the identity service (Keystone), and the credentials are property placeholders:

```yaml
- route:
    from:
      uri: direct:listProjects
      steps:
        - to:
            uri: openstack-keystone:http://controller:5000/v3
            parameters:
              username: "{{openstack.username}}"
              password: "{{openstack.password}}"
              project: "{{openstack.project}}"
              subsystem: projects
              operation: getAll
        - log:
            message: "Found ${body.size()} projects"
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The OpenStack Keystone endpoint is configured using URI syntax:

```
openstack-keystone:host
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (producer) | **Required** The URL of the OpenStack Identity service (Keystone) to authenticate with, for example [http://controller:5000/v3](http://controller:5000/v3). |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **config** (producer) | The openstack4j client configuration (org.openstack4j.core.transport.Config), for example to set connection and read timeouts, an SSLContext or a proxy. When not set, the openstack4j defaults are used. |  | Config |
| **domain** (producer) | The name of the domain the user belongs to, used to authenticate with Identity API V3. | default | String |
| **operation** (producer) | The operation to perform: create, get, getAll, update or delete, and for groups also addUserToGroup, checkUserGroup and removeUserFromGroup. |  | String |
| **password** (producer) | **Required** The password of the OpenStack user. |  | String |
| **project** (producer) | **Required** The ID of the project to scope the authentication to. |  | String |
| **subsystem** (producer) | 
**Required** The kind of Keystone resource to manage: regions, domains, projects, users or groups.

Enum values:

-   regions
    
-   domains
    
-   projects
    
-   users
    
-   groups
    





 |  | String |
| **username** (producer) | **Required** The name of the OpenStack user to authenticate as. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.openstack-keystone.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The OpenStack Keystone component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelOpenstackKeystoneDescription** (producer) Constant: [`DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/keystone/KeystoneConstants.html#DESCRIPTION) | The description of the region, domain, project, user or group. |  | String |
| **CamelOpenstackKeystoneDomainId** (group project user) Constant: [`DOMAIN_ID`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/keystone/KeystoneConstants.html#DOMAIN_ID) | ID of the domain. |  | String |
| **CamelOpenstackKeystoneParentId** (project) Constant: [`PARENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/keystone/KeystoneConstants.html#PARENT_ID) | The parent project ID. |  | String |
| **CamelOpenstackKeystonePassword** (user) Constant: [`PASSWORD`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/keystone/KeystoneConstants.html#PASSWORD) | User’s password. |  | String |
| **CamelOpenstackKeystoneEmail** (user) Constant: [`EMAIL`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/keystone/KeystoneConstants.html#EMAIL) | User’s email. |  | String |
| **CamelOpenstackKeystoneUserId** (group) Constant: [`USER_ID`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/keystone/KeystoneConstants.html#USER_ID) | ID of the user. |  | String |
| **CamelOpenstackKeystoneGroupId** (group) Constant: [`GROUP_ID`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/keystone/KeystoneConstants.html#GROUP_ID) | ID of the group. |  | String |
| **CamelOpenstackOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/common/OpenstackConstants.html#OPERATION) | The operation to perform. |  | String |
| **CamelOpenstackId** (producer) Constant: [`ID`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/common/OpenstackConstants.html#ID) | The ID of the resource to act on. |  | String |
| **CamelOpenstackName** (producer) Constant: [`NAME`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/common/OpenstackConstants.html#NAME) | The name of the resource, such as the volume, image or server to create, or the key pair or container to act on. |  | String |

## Message Body

The message body at each side of the OpenStack Keystone component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | Read by create and update only: a Region, Domain, Project, User or Group of openstack4j, or else the fields from headers such as CamelOpenstackName. The other operations take the ids from headers. |
| **Producer output** | `pojo`, `list`, `value`, `null` or `unchanged` | 
The Region, Domain, Project, User or Group of openstack4j created, read or updated (null when get finds none), a List of them for getAll, true or false for checkUserGroup; delete, addUserToGroup and removeUserFromGroup keep the body.

-   With `operation=create`: `pojo`
    
-   With `operation=get`: `pojo` or `null`
    
-   With `operation=getAll`: `list`
    
-   With `operation=update`: `pojo`
    
-   With `operation=delete`: `unchanged`
    
-   With `operation=addUserToGroup`: `unchanged`
    
-   With `operation=checkUserGroup`: `value` (`java.lang.Boolean`)
    
-   With `operation=removeUserFromGroup`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).