# Template Engines

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A template is a text with gaps, such as an e-mail. A template engine fills in the gaps with the data of the message, and the text becomes the new message body.

This route makes an e-mail from an order in JSON:

**Java**

```java
from("file:orders")
    .unmarshal().json()
    .to("freemarker:mail.ftl")
    .to("log:mail");
```

**XML**

```xml
<route>
    <from uri="file:orders"/>
    <unmarshal>
        <json/>
    </unmarshal>
    <to uri="freemarker:mail.ftl"/>
    <to uri="log:mail"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:orders
      steps:
        - unmarshal:
            json: {}
        - to:
            uri: freemarker:mail.ftl
        - to:
            uri: log:mail
```

The order, the template `mail.ftl` on the classpath, and the e-mail:

```json
{
  "customer": "Ann",
  "items": [ { "name": "Pen", "quantity": 2 }, { "name": "Ink", "quantity": 1 } ]
}
```

```text
Hello ${body.customer},

we send you:
<#list body.items as item>
- ${item.quantity} x ${item.name}
</#list>
```

```text
Hello Ann,

we send you:
- 2 x Pen
- 1 x Ink
```

Templates are on the classpath, such as in `src/main/resources`. For a file elsewhere, write `freemarker:file:templates/mail.ftl`.

## The same template in each engine

**FreeMarker**

```text
Hello ${body.customer},

we send you:
<#list body.items as item>
- ${item.quantity} x ${item.name}
</#list>
```

**Mustache**

```text
Hello {{{body.customer}}},

we send you:
{{#body.items}}
- {{{quantity}}} x {{{name}}}
{{/body.items}}
```

**Velocity**

```text
Hello ${body.customer},

we send you:
#foreach($item in $body.items)
- ${item.quantity} x ${item.name}
#end
```

**Thymeleaf**

```text
Hello [(${body.customer})],

we send you:
[# th:each="item : ${body.items}"]
- [(${item.quantity})] x [(${item.name})]
[/]
```

**JTE**

```text
@import org.apache.camel.component.jte.Model
@import java.util.Map
@import java.util.List
@param Model model
!{var order = (Map<String, Object>) model.body;}
Hello ${order.get("customer").toString()},

we send you:
@for(var item : (List<Map<String, Object>>) order.get("items"))
- ${item.get("quantity").toString()} x ${item.get("name").toString()}
@endfor
```

**MVEL**

```text
Hello @{body.customer},

we send you:
@foreach{item : body.items}- @{item.quantity} x @{item.name}
@end{}
```

**StringTemplate**

```text
Hello <body.customer>,

we send you:
<body.items:{item | - <item.quantity> x <item.name>
}>
```

**Chunk**

```text
Hello {$body.customer},

we send you:
{% loop in $body.items as $item %}
- {$item.quantity} x {$item.name}
{% endloop %}
```

-   Mustache: `{{name}}` escapes characters such as `&` for HTML, and `{{{name}}}` does not. So plain text needs three brackets.
    
-   Thymeleaf: this is a template for plain text, with the option `templateMode=TEXT`. For HTML, the values are in attributes of the tags, such as `th:text`.
    

## Which template engine to choose

  
| Engine | Artifact | Choose it |
| --- | --- | --- |
| [FreeMarker](../components/4.22.x/freemarker-component.md) | `camel-freemarker` | when you do not know which one: it does all kinds of text, with conditions, loops and formats |
| [Mustache](../components/4.22.x/mustache-component.md) | `camel-mustache` | for simple templates without logic, that other programming languages can use too |
| [Velocity](../components/4.22.x/velocity-component.md) | `camel-velocity` | for text such as e-mails, or when you have Velocity templates |
| [Thymeleaf](../components/4.22.x/thymeleaf-component.md) | `camel-thymeleaf` | for HTML that a browser can show without the engine too |
| [JTE](../components/4.22.x/jte-component.md) | `camel-jte` | when speed matters, or for templates in Java and Kotlin: it compiles them |
| [MVEL](../components/4.22.x/mvel-component.md) | `camel-mvel` | when you use the MVEL language already |
| [StringTemplate](../components/4.22.x/string-template-component.md) | `camel-stringtemplate` | for source code and other text with a strict form |
| [Chunk](../components/4.22.x/chunk-component.md) | `camel-chunk` | when you have Chunk templates |
| [XSLT](../components/4.22.x/xslt-component.md), [XSLT Saxon](../components/4.22.x/xslt-saxon-component.md) | `camel-xslt`, `camel-xslt-saxon` | when the message is XML |

For one or two lines, no engine is needed: [Simple](../components/4.22.x/languages/simple-language.md) can do it, also from a file, with `simple("resource:classpath:mail.txt")`.

To make many routes from one, see [Route Templates](route-template.md). This is another kind of template.

## Security

-   When you write HTML or XML, escape the data, so a customer cannot put a script into your page. Mustache and Thymeleaf do this on their own, with `{{name}}` and `th:text`. With FreeMarker, give the file the extension `ftlh`: `mail.ftlh`. The others need a function of the engine for it.
    
-   Leave the option `allowTemplateFromHeader` off. With it, a message header can say which template to run, and a template can run code.