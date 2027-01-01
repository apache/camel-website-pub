# DSL

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

## DSL components

See the following for usage of each component:

[DSL Modeline](dsl-modeline.md)

Read the JBang //DEPS comment lines of route source files, so the Camel CLI adds these dependencies when it runs the routes

[Java DSL (runtime compiled)](java-joor-dsl.md)

Compile Java DSL route files (.java) at runtime with jOOR and load their routes

[Jaxb XML Dsl](java-xml-jaxb-dsl.md)

Load routes, route templates and REST DSL from XML files (.xml, .camel.xml) with JAXB, slower than the parser of camel-xml-io-dsl

[Kamelet Main](kamelet-main.md)

Main class that the Camel CLI uses to run routes and Kamelets from source files, downloading the dependencies they need at startup

[Kamelet Main Support](kamelet-main-support.md)

Stub beans, data formats, languages, transformers and EIPs that Kamelet Main uses when the Camel CLI runs or transforms routes without their real dependencies

[XML Io Dsl](java-xml-io-dsl.md)

Load routes, route templates, REST DSL and beans from XML files (.xml, .camel.xml) with a fast parser generated for the Camel model

[YAML DSL](yaml-dsl.md)

Load routes, route templates, REST DSL and beans from YAML files (.yaml, .camel.yaml), and Kamelets from .kamelet.yaml files