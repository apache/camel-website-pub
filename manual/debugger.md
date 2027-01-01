# Debugger

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

With a debugger, you stop a message inside a route, look at its body and headers, and go on step by step. Camel has a debugger of its own, because in a route there is no line of Java code where a Java debugger could stop.

## Which Debugger to Use

 
| You want to | Use |
| --- | --- |
| Step through a route in the terminal | [`camel debug`](#_in_the_terminal) |
| Set breakpoints in a route in IntelliJ, VS Code or Eclipse | [The Camel plugin of your IDE](#_camel_route_debugger_through_jmx) |
| See what each step does to the message in a unit test | [A `DebugBreakpoint`](#_java_debugging_camel_routes_in_unit_tests) |
| Stop in your own Java code, such as a processor or a bean | The Java debugger of your IDE, as in any Java application. With the Camel CLI, start with [`camel run --jvm-debug`](camel-jbang-debugging.md#_java_debugging) |
| Write a debugger of your own | [The Java API](#_implementing_a_custom_debugger), or the [Backlog Debugger](backlog-debugger.md) over JMX |
| See the messages of a running application without stopping them | [Tracing messages](tracer.md) |
> **Warning**
> A debugger stops messages, and shows their content. Use it for development only.

## In the Terminal

```bash
camel debug orders.camel.yaml
```

Camel stops at the first step of each route. Here, the message `order 1` is about to get a header:

```text
Source: orders.camel.yaml                          History
------------------------------------------------   ------------------------------------------------------------
   9:                  id: setOrder                 0   (0ms) orders/from1       4:  timer:orders?period=5000
  10:                  constant:                    1   (5ms) orders/setOrder    8:  setBody[constant{order 1}]
  11:                    expression: "order 1"      2    ---> orders/setRegion  12:  setHeader[region]
  12: --->         - setHeader:
  13:                  id: setRegion
  14:                  name: region
  15:                  constant:
  16:                    expression: EU

orders/setRegion :     3 - Breakpoint(90ms)
 Exchange    (DefaultExchange)       InOnly       44248EF2ACD2E89-0000000000000000
 Message     (DefaultMessage)
 Body        (String) (size: 7 bytes)
 order 1

    Breakpoint suspended (i = step into (default), o = step over, s = skip over, N = step to index, e = edit message).
    Press ENTER to continue (q = quit).
```

Press ENTER to go to the next step. With `e`, you change the message before it goes on. To start at another step, and for all options, see [Debugging with the Camel CLI](camel-jbang-debugging.md).

## In Your IDE

These plugins add breakpoints to the routes in your editor:

-   [IntelliJ IDEA](https://plugins.jetbrains.com/plugin/9371-apache-camel)
    
-   [VS Code](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-debug-adapter-apache-camel)
    
-   [Eclipse](https://marketplace.eclipse.org/content/textual-debugging-apache-camel)
    
-   [Debug Adapter Server](https://github.com/camel-tooling/camel-debug-adapter), for other editors
    

The plugin connects to your application over JMX. Start the application so that it accepts this:

 
| Application | How |
| --- | --- |
| Camel CLI | `camel run orders.camel.yaml --prop=camel.debug.enabled=true` |
| Maven project | [`mvn camel:debug`](camel-maven-plugin.md#_cameldebug) |
| Any application | Add `camel-debug`, and `camel-management` for JMX |
| Spring Boot | Add `camel-debug-starter`, and set `camel.debug.jmx-connector-enabled = true` |

The address is `service:jmx:rmi:///jndi/rmi://localhost:1099/jmxrmi/camel`. It has no password, so keep the port closed for other machines.

Often, the first message is gone before you have set a breakpoint. To hold all messages until the plugin has connected, use one of these:

-   with Camel Main and the Camel CLI, `camel.debug.enabled = true` and `camel.debug.waitForAttach = true` in `application.properties`
    
-   the environment variable `CAMEL_DEBUGGER_SUSPEND=true`
    
-   the system property `-Dorg.apache.camel.debugger.suspend=true`. When the environment variable is set too, the variable wins
    

When the plugin disconnects, the messages are held again.

## In a Unit Test

With `camel-test-junit6`, a `DebugBreakpoint` is called before and after each step. Put the breakpoint of your IDE into one of its two methods, or write to the log:

_Java-only: a unit test that logs the message before and after each step_

```java
class DebugTest extends CamelTestSupport {

    private static final Logger LOG = LoggerFactory.getLogger(DebugTest.class);

    @Override
    protected void setupResources() {
        camelContextConfiguration().withBreakpoint(new DebugBreakpoint() {
            @Override
            protected void debugBefore(Exchange exchange, Processor processor,
                                       ProcessorDefinition<?> definition, String id, String label) {
                // set the breakpoint of your IDE on this line
                LOG.info("Before {} ({}): {}", id, label, exchange.getMessage().getBody());
            }

            @Override
            protected void debugAfter(Exchange exchange, Processor processor,
                                      ProcessorDefinition<?> definition, String id, String label, long timeTaken) {
                LOG.info("After {} ({}): {}", id, label, exchange.getMessage().getBody());
            }
        });
    }

    @Override
    protected RoutesBuilder createRouteBuilder() {
        return new RouteBuilder() {
            @Override
            public void configure() {
                from("direct:start")
                    .to("mock:a").id("a")
                    .transform(body().prepend("Hello ")).id("hello")
                    .to("mock:b").id("b");
            }
        };
    }

    @Test
    void greets() throws Exception {
        getMockEndpoint("mock:b").expectedBodiesReceived("Hello World");

        template.sendBody("direct:start", "World");

        MockEndpoint.assertIsSatisfied(context);
    }
}
```

The log shows which step changed the message:

```text
Before a (to[mock:a]): World
After a (to[mock:a]): World
Before hello (transform[prepend(body, Hello )]): World
After hello (transform[prepend(body, Hello )]): Hello World
Before b (to[mock:b]): Hello World
After b (to[mock:b]): Hello World
```

![Camel calls debugBefore before each step of the route and debugAfter after it; the from of the route has no call](_images/debugger-breakpoint-calls.svg)

### Without a Camel Debugger

In the Java DSL, a small processor is often enough. Add it where you want to look, and set the breakpoint of your IDE inside it:

_Java-only: a step only for a breakpoint_

```java
from("timer:demo")
    .bean("myBean", "hello")
    .process(e -> {
        Object body = e.getMessage().getBody(); // set the breakpoint here
    })
    .bean("myBean", "bye");
```

## Your Own Debugger in Java

The API is `org.apache.camel.spi.Debugger`, and `DefaultDebugger` is its implementation. You add a `Breakpoint`, and if you like a `Condition` for when it is called. Here, it is only called at the step with the id `say`:

_Java-only: a breakpoint for one step_

```java
Debugger debugger = new DefaultDebugger(context);
debugger.addBreakpoint(new BreakpointSupport() {
    @Override
    public void beforeProcess(Exchange exchange, Processor processor, NamedNode definition) {
        System.out.println("Before " + definition.getId() + ": " + exchange.getMessage().getBody());
    }
}, new Condition() {
    @Override
    public boolean matchProcess(Exchange exchange, Processor processor, NamedNode definition, boolean before) {
        return "say".equals(definition.getId());
    }

    @Override
    public boolean matchEvent(Exchange exchange, CamelEvent.ExchangeEvent event) {
        return false;
    }
});
context.setDebugger(debugger);
context.setDebugging(true);
```

Do this before the `CamelContext` starts. Without `setDebugging(true)`, the breakpoint is never called. The message waits while your method runs.

## See Also

-   [Debugging with the Camel CLI](camel-jbang-debugging.md)
    
-   [Backlog Debugger](backlog-debugger.md), for authors of tools
    
-   [Tracing messages](tracer.md)
    
-   [Troubleshooting](troubleshooting.md)