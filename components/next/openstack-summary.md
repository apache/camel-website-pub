# OpenStack

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 2.19**

The OpenStack component is a component for managing your [OpenStack](https://www.openstack.org//) applications.

## OpenStack components

See the following for usage of each component:

[OpenStack Cinder](openstack-cinder-component.md)

Manage volumes and volume snapshots in OpenStack Cinder block storage.

[OpenStack Glance](openstack-glance-component.md)

Manage virtual machine images in OpenStack Glance.

[OpenStack Keystone](openstack-keystone-component.md)

Manage regions, domains, projects, users and groups in the OpenStack Keystone identity service.

[OpenStack Neutron](openstack-neutron-component.md)

Manage networks, subnets, ports and routers in OpenStack Neutron.

[OpenStack Nova](openstack-nova-component.md)

Manage servers, flavors and key pairs in OpenStack Nova compute.

[OpenStack Swift](openstack-swift-component.md)

Store and retrieve objects and manage containers in OpenStack Swift object storage.

## Installation

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-openstack</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```