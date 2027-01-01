# Remove Property

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Remove Property EIP allows you to remove a single property from the `Exchange`.

## Options

The Remove Property eip supports 0 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | Sets the note of this node. |  | String |
| **description** | Sets the description of this node. |  | String |
| **disabled** | Disables this EIP from the route. | false | Boolean |
| **name** | **Required** Name of property to remove. |  | String |

## Exchange properties

The Remove Property eip has no exchange properties.

## Example

We want to remove an exchange property with key "myProperty" from the exchange:

**Java**

```java
from("seda:b")
  .removeProperty("myProperty")
  .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="seda:b"/>
  <removeProperty name="myProperty"/>
  <to uri="mock:result"/>
</route>
```

## See Also

Camel provides the following EIPs for removing headers or exchange properties:

-   [Remove Header](removeHeader-eip.md): To remove a single header
    
-   [Remove Headers](removeHeaders-eip.md): To remove one or more message headers
    
-   [Remove Property](#): To remove a single exchange property
    
-   [Remove Properties](removeProperties-eip.md): To remove one or more exchange properties