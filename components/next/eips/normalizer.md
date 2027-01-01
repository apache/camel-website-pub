# Normalizer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

You get the same kind of message in several formats, for example customers from two systems. The Normalizer changes them all to one format, so the rest of the route has to know only this one.

It is the [Normalizer](https://www.enterpriseintegrationpatterns.com/patterns/messaging/Normalizer.html) from the [EIP patterns](enterprise-integration-patterns.md) book. In Camel, you build it from two other patterns: a [Choice](choice-eip.md) finds out the format, and a [Message Translator](message-translator.md) for each format changes it.

![Messages in different formats go through a router to a translator for their format, and come out in a common format](_images/eip/NormalizerDetail.gif)

## Example

One system sends an `<employee>`, the other one a `<customer>`. Both become a `Person`:

**Java**

```java
from("direct:start")
    .choice()
        .when().xpath("/employee")
            .to("bean:normalizer?method=employeeToPerson")
        .when().xpath("/customer")
            .to("bean:normalizer?method=customerToPerson")
    .end()
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <choice>
    <when>
      <xpath>/employee</xpath>
      <to uri="bean:normalizer?method=employeeToPerson"/>
    </when>
    <when>
      <xpath>/customer</xpath>
      <to uri="bean:normalizer?method=customerToPerson"/>
    </when>
  </choice>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - choice:
            when:
              - expression:
                  xpath:
                    expression: /employee
                steps:
                  - to:
                      uri: bean:normalizer
                      parameters:
                        method: employeeToPerson
              - expression:
                  xpath:
                    expression: /customer
                steps:
                  - to:
                      uri: bean:normalizer
                      parameters:
                        method: customerToPerson
        - to:
            uri: mock:result
```

The route, drawn by Camel:

![Diagram: from direct:start to a choice with two branches, for an employee and for a customer, each with a bean that makes a person of it, and then to mock:result](_images/eip/route-normalizer.png)

The bean has one method for each format. `@XPath` takes the value out of the XML message, and what the method returns is the new body:

_Java-only: the bean that changes the messages_

```java
import org.apache.camel.BindToRegistry;
import org.apache.camel.language.xpath.XPath;

@BindToRegistry("normalizer")
public class MyNormalizer {

    public Person employeeToPerson(@XPath("/employee/name/text()") String name) {
        return new Person(name);
    }

    public Person customerToPerson(@XPath("/customer/@name") String name) {
        return new Person(name);
    }
}
```

_Java-only: the common format_

```java
public record Person(String name) {
}
```

 
| Incoming message | Body at the end |
| --- | --- |
| `<employee><name>Anna</name></employee>` | `Person[name=Anna]` |
| `<customer name="Ben"/>` | `Person[name=Ben]` |
| `<other/>` | `<other/>`, not changed |

The annotation is in `camel-xpath`. With the Camel CLI, run the example with `camel run * --dep=camel-xpath`.

## Tips

-   A message in an unknown format goes on as it is, as the last row shows. Add an `otherwise` that [throws an exception](throwException-eip.md) or sends it to another endpoint.
    
-   When each system has its own endpoint, such as its own queue or folder, you know the format already. Then you need no Choice: write one small route for each system, and let all of them end at the same `direct` endpoint.
    
-   With many formats, the Choice gets long. When a header has the name of the format, [To D](toD-eip.md) can take the bean from it, such as `bean:${header.format}`. Do this only when you set the header yourself, not a client.
    
-   When many routes need the same change, declare a [Transformer](../../../manual/transformer.md) once.