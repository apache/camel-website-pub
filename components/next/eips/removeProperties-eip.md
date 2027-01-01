# Remove Properties

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Removes all exchange properties whose names match a pattern. For one property, use [Remove Property](removeProperty-eip.md).

## Remove properties by pattern

To remove all exchange properties that start with `Foo` then use `Foo*` as shown:

**Java**

```java
from("seda:b")
  .removeProperties("Foo*")
  .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="seda:b"/>
  <removeProperties pattern="Foo*"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:b
      steps:
        - removeProperties:
            pattern: "Foo*"
        - to:
            uri: mock:result
```

The pattern is the exact name, a name that ends with `*`, or a regular expression. Upper and lower case do not matter.

## Keeping some properties

The `excludePattern` option keeps the exchange properties it matches, with the same rules as `pattern`. It is a single pattern: to keep several properties, use a regular expression with `|` (a comma does not separate patterns). In Java, you can also give several exclude patterns as arguments.

The following removes the exchange properties that start with `Foo`, except `FooKeep` and `FooToo`:

**Java**

```java
from("seda:b")
  .removeProperties("Foo*", "FooKeep", "FooToo")
  .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="seda:b"/>
  <removeProperties pattern="Foo*" excludePattern="FooKeep|FooToo"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:b
      steps:
        - removeProperties:
            pattern: "Foo*"
            excludePattern: "FooKeep|FooToo"
        - to:
            uri: mock:result
```

## Remove all properties

`*` removes all of them:

**Java**

```java
from("seda:b")
  .removeProperties("*")
  .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="seda:b"/>
  <removeProperties pattern="*"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:b
      steps:
        - removeProperties:
            pattern: "*"
        - to:
            uri: mock:result
```

> **Warning**
> EIPs keep their state in exchange properties. So after `*`, EIPs such as [Split](split-eip.md) around this step can miss theirs. Remove only your own properties, by giving them a common prefix.

## See Also

Camel provides the following EIPs for removing headers or exchange properties:

-   [Remove Header](removeHeader-eip.md): To remove a single header
    
-   [Remove Headers](removeHeaders-eip.md): To remove one or more message headers
    
-   [Remove Property](removeProperty-eip.md): To remove a single exchange property
    
-   [Remove Properties](#): To remove one or more exchange properties
    

## Options

The Remove Properties eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **pattern** | **Required** Name or pattern of properties to remove. Supports exact match, wildcard (ending with \*), and regular expression (all case-insensitive). |  | String |
| **excludePattern** | Name or pattern of properties to not remove. Supports exact match, wildcard (ending with \*), and regular expression (all case-insensitive). To keep several properties, use a regular expression such as prop1|prop3. |  | String |

## Message Body

The message body at each side of the Remove Properties EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Removes exchange properties: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).