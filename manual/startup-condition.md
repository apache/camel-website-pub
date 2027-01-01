# Startup Conditions

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A _startup condition_ holds back the start of the routes until something is there: a file that another container writes, an environment variable, or a database that must be up first.

```properties
camel.startupcondition.enabled = true
camel.startupcondition.fileExists = /etc/shop/ready
camel.startupcondition.timeout = 60000
```

Camel looks twice a second if the file is there, and starts when it is:

```text
Waiting for file: /etc/shop/ready
Waited 2s for startup conditions to continue...
```

When it is not there after 60 seconds, the application ends with an error.

> **Tip**
> Many routes do not need this. When a broker or a server is down for a while, the [supervising route controller](route-controller.md) starts the other routes and tries again later with the ones that failed.

## Options

  
| Option | Default | Description |
| --- | --- | --- |
| `camel.startupcondition.enabled` | `false` | Check the conditions. Without this, the other options do nothing. |
| `camel.startupcondition.fileExists` |  | Wait for this file. |
| `camel.startupcondition.environmentVariableExists` |  | This environment variable must be there, and not be empty. |
| `camel.startupcondition.customClassNames` |  | Your own conditions, as class names with a comma between them. |
| `camel.startupcondition.interval` | `500` | How many milliseconds to wait between two checks. |
| `camel.startupcondition.timeout` | `20000` | How many milliseconds to wait for all conditions together. |
| `camel.startupcondition.onTimeout` | `stop` | What to do after that time: `stop` does not start the routes. With Camel Main, the application ends. `fail` is the same, and the start of the `CamelContext` throws an exception too. `ignore` logs a warning, and starts the routes. |

An environment variable does not change while the application runs. So this condition is there to stop with a clear message when it was forgotten.

## Your own condition

This condition waits for a database:

```java
package com.foo;

public class DatabaseReady implements StartupCondition {

    @Override
    public String getWaitMessage() {
        return "Waiting for the database";
    }

    @Override
    public String getFailureMessage() {
        return "The database does not answer";
    }

    @Override
    public boolean canContinue(CamelContext context) {
        try (Socket socket = new Socket()) {
            socket.connect(new InetSocketAddress("db", 5432), 1000);
            return true;
        } catch (IOException e) {
            return false; // try again later
        }
    }
}
```

Set its class name in the configuration:

```properties
camel.startupcondition.enabled = true
camel.startupcondition.customClassNames = com.foo.DatabaseReady
```

When `canContinue` throws an exception, Camel does not try again, and does not start.

When you start the `CamelContext` yourself, add the condition in Java:

```java
StartupConditionStrategy strategy = context.getCamelContextExtension()
    .getContextPlugin(StartupConditionStrategy.class);
strategy.setEnabled(true);
strategy.addStartupCondition(new DatabaseReady());
```

A condition can also be a bean, such as in `camel.beans`, or a class with `@BindToRegistry`. Camel Main creates these beans later, so Camel checks them in a second round, when the `CamelContext` starts. That round has its own `timeout`, so the total wait can be up to twice as long.