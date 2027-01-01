# OpenStack Glance

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

> **Warning**
> **Deprecated:** This openstack-glance is deprecated and may be removed in a future release.

The Openstack Glance component allows messages to be sent to an OpenStack image services.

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
openstack-glance://hosturl[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (9) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (12) | [Message Body](#_generated_body)

## Usage

 
| Operation | Description |
| --- | --- |
| `reserve` | Reserve image. |
| `create` | Create a new image. |
| `update` | Update image. |
| `upload` | Upload image. |
| `get` | Get the image. |
| `getAll` | Get all images. |
| `delete` | Delete the image. |

### Example

The following route lists the images. The endpoint is the address of the identity service (Keystone), and the credentials are property placeholders:

```yaml
- route:
    from:
      uri: direct:listImages
      steps:
        - to:
            uri: openstack-glance:http://controller:5000/v3
            parameters:
              username: "{{openstack.username}}"
              password: "{{openstack.password}}"
              project: "{{openstack.project}}"
              operation: getAll
        - log:
            message: "Found ${body.size()} images"
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The OpenStack Glance endpoint is configured using URI syntax:

```
openstack-glance:host
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (producer) | **Required** The URL of the OpenStack Identity service (Keystone) to authenticate with, for example [http://controller:5000/v3](http://controller:5000/v3). |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiVersion** (producer) | 
The version of the OpenStack Identity API to authenticate with: V3 or V2.

Enum values:

-   V2
    
-   V3
    





 | V3 | String |
| **config** (producer) | The openstack4j client configuration (org.openstack4j.core.transport.Config), for example to set connection and read timeouts, an SSLContext or a proxy. When not set, the openstack4j defaults are used. |  | Config |
| **domain** (producer) | The name of the domain the user belongs to, used to authenticate with Identity API V3 (not used with V2). | default | String |
| **operation** (producer) | The operation to perform: reserve, create, upload, update, get, getAll or delete. |  | String |
| **password** (producer) | **Required** The password of the OpenStack user. |  | String |
| **project** (producer) | **Required** The ID of the project to scope the authentication to (the tenant ID with Identity API V2). |  | String |
| **username** (producer) | **Required** The name of the OpenStack user to authenticate as. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.openstack-glance.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The OpenStack Glance component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelOpenstackGlanceDiskFormat** (producer) Constant: [`DISK_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/glance/GlanceConstants.html#DISK_FORMAT) | 
The disk format of the image, such as RAW, QCOW2, VMDK or ISO.

Enum values:

-   RAW
    
-   VHD
    
-   VMDK
    
-   VDI
    
-   ISO
    
-   QCOW2
    
-   AKI
    
-   ARI
    
-   AMI
    
-   UNRECOGNIZED
    





 |  | DiskFormat |
| **CamelOpenstackGlanceContainerFormat** (producer) Constant: [`CONTAINER_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/glance/GlanceConstants.html#CONTAINER_FORMAT) | 

The container format of the image, such as BARE, OVF or DOCKER.

Enum values:

-   BARE
    
-   OVF
    
-   AKI
    
-   ARI
    
-   AMI
    
-   DOCKER
    
-   UNRECOGNIZED
    





 |  | ContainerFormat |
| **CamelOpenstackGlanceOwner** (producer) Constant: [`OWNER`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/glance/GlanceConstants.html#OWNER) | The owner of the image (a project ID). |  | String |
| **CamelOpenstackGlanceIsPublic** (producer) Constant: [`IS_PUBLIC`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/glance/GlanceConstants.html#IS_PUBLIC) | Whether the image is publicly available. |  | Boolean |
| **CamelOpenstackGlanceMinRam** (producer) Constant: [`MIN_RAM`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/glance/GlanceConstants.html#MIN_RAM) | The minimum amount of RAM in MB needed to boot the image. |  | Long |
| **CamelOpenstackGlanceMinDisk** (producer) Constant: [`MIN_DISK`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/glance/GlanceConstants.html#MIN_DISK) | The minimum disk size in GB needed to boot the image. |  | Long |
| **CamelOpenstackGlanceSize** (producer) Constant: [`SIZE`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/glance/GlanceConstants.html#SIZE) | The size of the image data in bytes. |  | Long |
| **CamelOpenstackGlanceChecksum** (producer) Constant: [`CHECKSUM`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/glance/GlanceConstants.html#CHECKSUM) | The MD5 checksum of the image data. |  | String |
| **CamelOpenstackOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/common/OpenstackConstants.html#OPERATION) | The operation to perform. |  | String |
| **CamelOpenstackId** (producer) Constant: [`ID`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/common/OpenstackConstants.html#ID) | The ID of the resource to act on. |  | String |
| **CamelOpenstackName** (producer) Constant: [`NAME`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/common/OpenstackConstants.html#NAME) | The name of the resource, such as the volume, image or server to create, or the key pair or container to act on. |  | String |
| **CamelOpenstackProperties** (producer) Constant: [`PROPERTIES`](https://javadoc.io/doc/org.apache.camel/camel-openstack/latest/org/apache/camel/component/openstack/common/OpenstackConstants.html#PROPERTIES) | Free-form key/value properties to set on the image. |  | Map |

## Message Body

The message body at each side of the OpenStack Glance component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
For create and upload the image data: an InputStream, a File, a URL or a Payload of openstack4j, or else a body that converts to an InputStream such as text, bytes or the file of the file consumer. reserve and update take an Image of openstack4j, or else the fields from headers such as CamelOpenstackName.

-   With `operation=create`: `stream`, `file`, `text`, `bytes` or `pojo`
    
-   With `operation=upload`: `stream`, `file`, `text`, `bytes` or `pojo`
    





 |
| **Producer output** | `pojo`, `list`, `null` or `unchanged` | 

The Image of openstack4j reserved, created, uploaded, updated or read (null when get finds none), a List of them for getAll; delete keeps the body.

-   With `operation=reserve`: `pojo`
    
-   With `operation=create`: `pojo`
    
-   With `operation=upload`: `pojo`
    
-   With `operation=update`: `pojo`
    
-   With `operation=get`: `pojo` or `null`
    
-   With `operation=getAll`: `list`
    
-   With `operation=delete`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).