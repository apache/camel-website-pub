# LRA

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 2.21**

With this module, the [Saga EIP](../eips/saga-eip.md) works in production, also over several applications. A coordinator that follows the [LRA specification](https://github.com/eclipse/microprofile-lra) of MicroProfile remembers the sagas, and calls your application to complete or compensate a step.

Read how to use it on the page of the Saga EIP:

-   [Start a coordinator, and add this module](../eips/saga-eip.md#_using_the_lra_saga_service), with the Camel CLI, Camel Main or Spring Boot
    
-   [Keep the callbacks of the coordinator safe](../eips/saga-eip.md#_signing_the_participant_callbacks)