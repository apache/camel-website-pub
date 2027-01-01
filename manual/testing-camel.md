# Testing Camel

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

## Basic testing

After you have [built](building.md) the code, test your changes. The project follows the [Apache Maven](https://maven.apache.org) conventions for building and testing the code.

The [Maven Surefire Plugin](https://maven.apache.org/surefire/maven-surefire-plugin/) runs the unit tests and the [Maven Failsafe Plugin](https://maven.apache.org/surefire/maven-failsafe-plugin/) runs the integration tests. Run them in the folder of the module you changed, not for the whole project.

To run the unit tests:

```bash
mvn test
```

To run the integration tests:

```bash
mvn verify
```

> **Note**
> The command `mvn verify` will also run the unit tests.

The set of tests executed may differ according to the platform, operating system and Java version used.

> **Note**
> CI tests every pull request. Still, make sure that your change works before you send it.

### Unit Tests versus Integration Tests

Camel is an integration framework: it depends on external systems to produce and consume data, so the line between unit and integration tests is not always clear.

Tests must follow this naming convention:

  
| Suffix | Example | Kind of test |
| --- | --- | --- |
| `*Test.java` | `MyComponentTest.java` | Unit test, run by Surefire |
| `*IT.java` | `MyComponentIT.java` | Integration test, run by Failsafe |
| `*ManualTest.java` | `MyComponentManualTest.java` | Manual test, not run by the build |

## Implementing new tests

Every change needs tests. Writing them involves three things:

1.  writing testable code
    
2.  writing Apache Camel tests
    
3.  simulating the infrastructure
    

### Writing testable code

Camel has many features that make testing easier. The [Testing](testing.md) page in the User Manual provides detailed information and examples for writing Camel tests.

> **Note**
> Although the testing information on the User Manual is aimed at Camel users, the same features are also used to test Camel itself.

### Writing Apache Camel tests

There is no single recipe for a test, but there are things to avoid and good practices to follow.

**Things to avoid**:

-   Calling `Thread.sleep` in tests
    
-   Disabling tests without providing a reason (when needed, create a Jira ticket and use that as part of the reason string)
    
-   Writing large tests
    
-   Writing assertions without a fail message
    
-   Writing custom profiles for enabling/disabling tests
    

**Good things to do**:

-   Wait for asynchronous results with `MockEndpoint.assertIsSatisfied(context)`, or with the [Awaitility](http://www.awaitility.org/) library and an explicit `atMost`
    
-   Writing small tests
    
-   Providing fail messages for assertions
    

### Tests must survive CI load and parallelism

On CI, the tests run on busy machines: modules build in parallel, several test forks run at the same time, and a fork runs many test classes. A test that passes on a quiet laptop can fail there. So:

-   Do not rely on timing: use a generous timeout (10 to 30 seconds) in Awaitility, and never assert exact durations.
    
-   Do not use fixed ports: use port 0 and read back the bound port, or `AvailablePortFinder.find()` of `camel-test-junit6`.
    
-   Do not share files: use a JUnit `@TempDir` or a folder below `target/` that is unique to the test.
    
-   Restore what the test changes (system properties, static fields, the default `Locale` or `TimeZone`), and stop what it starts.
    
-   Do not rely on the order of the test methods, nor on a fresh JVM.
    
-   When a test needs an exclusive resource, use `@ResourceLock` instead of hoping nobody else uses it.
    

To reproduce a flaky test, run the module several times with `-Dcamel.surefire.forkCount=8`.

### Simulating the test infrastructure

In many cases, it may be necessary to access or simulate access to a certain infrastructure to execute the tests.

As an integration framework, by nature, Camel needs to interact with other systems to execute its tests.

> **Note**
> Typical assumptions made when writing tests for user-level applications, don’t necessarily translate well to Camel. In many cases, it is necessary to evaluate the specific needs and requirements of each component. For instance, assumptions about whether it’s OK or not to reuse resources, whether data ordering matters, and a lot more have to be evaluated per-component.

Camel has a growing library of reusable services for the [test infrastructure](test-infra.md).

These components are located in the test-infra module and provide support for simulating message brokers, cloud environments, databases, and much more.

Using them is usually as simple as registering them as JUnit extensions:

```java
@RegisterExtension
static NatsService service = NatsServiceFactory.createService();
```

Then use the methods of the service, for example to get its address. They vary from service to service.

To write a new test-infra service, see [Test Infra](test-infra.md).

For timing bugs of a consumer (commit, acknowledge, reconnect), see the deterministic simulation tests of [camel-test-dst](../components/next/others/test-dst.md). To check that a processor or a component keeps the contract of `AsyncProcessor`, see [camel-sanitizer](../components/next/others/sanitizer.md).