# Microprofile Fault Tolerance

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 3.3**

This component supports the Circuit Breaker EIP with the MicroProfile Fault Tolerance library.

For more details, see the [Circuit Breaker EIP](../eips/circuitBreaker-eip.md) documentation.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-microprofile-fault-tolerance</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```