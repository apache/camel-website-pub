# AI Tool - Security

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to AI Tool](../ai-tool-component.md)

The model decides which tool it calls, and with which values. These are the means to keep it in its limits. They are checked before the route of the tool starts, and the model cannot change them.

## Roles

Only callers with the role `finance` can use this tool. The calling route sets the roles, as a `List` or `Set` of texts:

**Java**

```java
from("direct:assistant")
    .setProperty("CamelAiToolSecurityPrincipalRoles", simple("${bean:login?method=roles}"))
    .to("openai:chat-completion?tags=erp");

from("ai-tool:orderCosts?tags=erp"
    + "&description=Gives the costs of an order"
    + "&parameter.orderId=integer&allowedRoles=finance,controlling")
    .setBody(simple("Order ${header.orderId} costs 120 euro"));
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:assistant"/>
    <setProperty name="CamelAiToolSecurityPrincipalRoles">
      <simple>${bean:login?method=roles}</simple>
    </setProperty>
    <to uri="openai:chat-completion?tags=erp"/>
  </route>
  <route>
    <from uri="ai-tool:orderCosts?tags=erp&amp;
               description=Gives the costs of an order&amp;
               parameter.orderId=integer&amp;
               allowedRoles=finance,controlling"/>
    <setBody>
      <simple>Order ${header.orderId} costs 120 euro</simple>
    </setBody>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:assistant
      steps:
        - setProperty:
            name: CamelAiToolSecurityPrincipalRoles
            expression:
              simple:
                expression: "${bean:login?method=roles}"
        - to:
            uri: openai:chat-completion
            parameters:
              tags: erp

- route:
    from:
      uri: ai-tool:orderCosts
      parameters:
        tags: erp
        description: Gives the costs of an order
        parameter.orderId: integer
        allowedRoles: finance,controlling
      steps:
        - setBody:
            expression:
              simple:
                expression: "Order ${header.orderId} costs 120 euro"
```

The bean `login` is yours. It gives the roles of the user who is logged in. When the role is missing, the model gets `Access denied: not authorized to call tool 'orderCosts'`, and tells it to the user.

-   One of the roles is enough. With `allRolesRequired=true`, all are needed. The names must be exactly the same
    
-   **Without the property, every call is refused.** A role in a header or a parameter does not count
    
-   Over MCP, Camel sets the property from the token of the caller, see [MCP Server Security](mcp-server-security.md). A caller with basic authentication or over stdio has no roles, so the tool refuses it
    

To have the same rule for all tools, set it on the component. A tool can set other roles, but it cannot turn off the check:

```properties
camel.component.ai-tool.allowed-roles = staff
```

## A Policy for Other Rules

For rules such as "only orders below 1,000 euro", use an `authorizationPolicy`. This can be [Cedar](../cedar-component.md), [OPA](../opa-component.md), or a class of your own:

_Java-only: a policy that refuses high sums_

```java
public class LimitPolicy implements AuthorizationPolicy {

    public void beforeWrap(Route route, NamedNode definition) {
        // nothing to prepare
    }

    public Processor wrap(Route route, Processor processor) {
        return exchange -> {
            Integer sum = exchange.getMessage().getHeader("sum", Integer.class);
            if (sum == null || sum > 1000) {
                throw new CamelAuthorizationException("Too much", exchange);
            }
            processor.process(exchange);
        };
    }
}
```

Name the bean on one tool with `authorizationPolicy=#limitPolicy`, or for all tools:

```properties
camel.component.ai-tool.authorization-policy = #limitPolicy
```

-   Who the caller is must come from an exchange property or a checked token. **The headers are the values of the model**
    
-   OPA sends all headers to its server by default. Set `includeHeaders`, so that a rule cannot take a value of the model for the user
    
-   With `allowedRoles` and a policy, both must agree. The roles are checked first
    
-   The model only gets the general text from above, and not the text of your exception. That one is in the log
    

## Who Calls over MCP

When a client calls the tool over [MCP](mcp-server.md) with a token, Camel sets these exchange properties:

 
| Property | Value |
| --- | --- |
| `CamelAiToolSecurityPrincipalName` | The name of the user |
| `CamelAiToolSecurityPrincipalRoles` | The roles. Camel takes the first of the claims `roles`, `realm_access.roles` and `groups` that is a list |
| `CamelMcpSecurityPrincipal` | The user object of the server, for your own code |

-   Only the HTTP server of Camel Main and the Camel CLI sets them in this version
    
-   A property is missing when the server does not know the value. Treat this as not allowed
    
-   The policies for Keycloak, Spring Security and Shiro do not read them yet
    

## See Refused Calls

The route of the tool does not start, so it has no trace and no event. Each refused call is in the log as a `WARN`, and is sent as an event. With this, you can count them:

_Java-only: count the refused calls_

```java
getContext().getManagementStrategy().addEventNotifier(new EventNotifierSupport() {
    @Override
    public void notify(CamelEvent event) {
        if (event instanceof AiEvent.ToolCallDeniedEvent denied) {
            log.warn("Refused: {}", denied.getToolName());
        }
    }
});
```

## Settings from a Bean

An `AiToolConfiguration` bean can hold the settings, and is named with `configuration=#toolDefaults`. An option on the same place wins over the bean. What a tool and its bean do not set comes from the component, so the rules of the component stay.