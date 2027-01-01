# Sort

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Sort EIP sorts a list, such as the lines of a file, or the objects in the message body. It is a [Message Translator](message-translator.md): the message goes in, and comes out with the sorted list as the body, a `java.util.List`.

## Example

This route reads text files, and sorts the lines of each file:

**Java**

```java
from("file:inbox")
    .sort(body().tokenize("\n"))
    .to("bean:myService?method=processLines");
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <sort>
    <tokenize token="\n"/>
  </sort>
  <to uri="bean:myService?method=processLines"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - sort:
            expression:
              tokenize:
                token: "\n"
        - to:
            uri: bean:myService
            parameters:
              method: processLines
```

The [expression](../../../manual/expression.md) says what to sort. Here, `tokenize` splits the text of the file at every line break. The bean gets one message for the file, with all the sorted lines in a list.

-   When the body is a list already, leave the expression out in XML and YAML, or use `sort(body())` in Java.
    
-   To go on with one message for each line, add a [Split](split-eip.md) after the Sort.
    
-   The whole list is in memory, so Sort is not for very big files.
    

## What Is the Order?

 
| The list has | Order |
| --- | --- |
| Numbers | `9`, `10`, `100` |
| Text, also the lines of a file | In the order of the characters: `10`, `100`, `9`, `A`, `B`, `a`. So numbers in text do not sort as numbers, and `B` comes before `a`. |
| Objects that implement `Comparable`, such as dates | Their natural order |
| Other objects | No useful order. Use a comparator. |

## Using a Comparator

For any other order, use your own `java.util.Comparator`. This one sorts text as numbers:

_Java-only: a comparator_

```java
public class NumberComparator implements Comparator<String> {

    @Override
    public int compare(String a, String b) {
        return Integer.compare(Integer.parseInt(a), Integer.parseInt(b));
    }
}
```

Refer to the class with `#class:`, and Camel creates the comparator:

**Java**

```java
from("file:inbox")
    .sort().tokenize("\n").comparator("#class:com.acme.NumberComparator")
    .to("bean:myService?method=processLines");
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <sort comparator="#class:com.acme.NumberComparator">
    <tokenize token="\n"/>
  </sort>
  <to uri="bean:myService?method=processLines"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - sort:
            comparator: "#class:com.acme.NumberComparator"
            expression:
              tokenize:
                token: "\n"
        - bean:
            ref: myService
            method: processLines
```

Or refer to a bean in the [Registry](../../../manual/registry.md) by its name, here `myComparator`:

**Java**

```java
from("file:inbox")
    .sort().tokenize("\n").comparator("myComparator")
    .to("bean:myService?method=processLines");
```

**XML**

```xml
<route>
    <from uri="file:inbox"/>
    <sort comparator="myComparator">
        <tokenize token="\n"/>
    </sort>
    <to uri="bean:myService?method=processLines"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - sort:
            comparator: myComparator
            expression:
              tokenize:
                token: "\n"
        - to:
            uri: bean:myService
            parameters:
              method: processLines
```

In Java, you can also use the comparator itself: `.sort(body(), new NumberComparator())`.

## Options

The Sort eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | The expression to use for sorting. The message body is split into a list, sorted using this expression as the comparator key, and then reassembled. |  | ExpressionDefinition |
| **comparator** | Sets a reference to lookup for the comparator to use for sorting. |  | Comparator |

## Message Body

The message body at each side of the Sort EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `list` (`java.util.List`) | The sorted List. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).