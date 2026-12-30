# Injector

The [Injector](https://www.javadoc.io/doc/org.apache.camel/camel-api/latest/org/apache/camel/spi/Injector.html) is a pluggable strategy that creates the objects Camel needs from a class, such as beans, processors and type converters, and injects their dependencies. A runtime such as Spring plugs in its own injector, so these objects are created by its container.

 
| Injector | How it creates objects |
| --- | --- |
| `DefaultInjector` (core) | With the public no-arg constructor (or a static factory method), and then the Camel bean post processing, which handles annotations such as `@EndpointInject` and `@BindToRegistry`. It does not autowire constructor parameters. |
| `SpringInjector` (`camel-spring`) | With the Spring bean factory, so Spring autowires the dependencies. |

A custom injector is set with `CamelContext.setInjector(injector)`. Most applications never need one: the runtime (Camel Main, Spring Boot, Quarkus) sets up the right injector.

See [Bean Integration](bean-integration.md) for the annotations that the bean post processing handles.