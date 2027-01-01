# JBoss Fuse migration

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel Kit modernizes JBoss Fuse 6.x and 7.x projects to Camel 4 with YAML DSL routes. This migration pack handles Red Hat-specific components, dependencies with `redhat-` or `fuse-` version qualifiers, and Fuse-specific configurations that differ from upstream Apache Camel.

> **Note**
> Fuse migration is now a separate pack from general Camel upgrades. Use `--source-platform fuse` to explicitly select this pack, or let auto-detection identify it via the `org.jboss.redhat-fuse` BOM or version qualifiers.

## Supported versions

  
| Fuse Version | Camel Version | Detection |
| --- | --- | --- |
| 6.x | 2.17.x, 2.18.x | Fuse BOM version, or Camel 2.x `.redhat-` qualifier |
| 7.x | 2.21.x, 2.23.x | Fuse BOM version, or Camel 2.x `.fuse-`/`.redhat-` qualifier |

## Detection criteria

Camel Kit detects Fuse projects from these supported inputs:

1.  **BOM dependencies**: `org.jboss.redhat-fuse:fuse-springboot-bom` and supported Fuse BOM coordinates recorded in the POM
    
2.  **Camel version qualifiers**: `.fuse-` qualifiers, or `.redhat-` qualifiers on Camel 2.x dependencies
    

The detector does not infer a Fuse source from `fuse.version`, `jboss.fuse.bom.version`, or a Fabric8 plugin alone. Red Hat Camel 3.x is not classified as Fuse by the Camel 2.x `.redhat-` rule.

## Several Fuse applications in one workspace

Fuse evidence is read per Maven module, so a Camel 4 application next to a Fuse application is not included in the Fuse graph. When two or more Fuse modules are found, `init` and `graph generate` stop and list them; run the command from the module you want to migrate. A Fuse BOM in one module does not hide an independent upstream Camel 2.x/3.x module beside it: both families are offered, and each explicit choice keeps only its own module’s routes.

## Fuse-specific considerations

### Red Hat component mappings

Fuse includes Red Hat-supported components that may need special handling:

-   **ActiveMQ/AMQ**: Camel Kit validates ActiveMQ Classic vs AMQ Broker component compatibility
    
-   **Fabric8**: OSGi and Fabric8 deployment patterns are migrated to standalone Spring Boot or Quarkus
    
-   **Fuse Console**: Hawtio-based monitoring is documented as a separate deployment
    
-   **CXF**: Red Hat Build of Apache CXF configurations are migrated to upstream CXF
    

### Version compatibility

When migrating from Fuse 6.x or 7.x, you are responsible for verifying version compatibility of non-Camel ecosystem dependencies such as:

-   ActiveMQ Classic / AMQ Broker
    
-   Artemis / AMQ
    
-   Apicurio
    
-   3scale
    

Consult Red Hat product compatibility matrices at [https://access.redhat.com/](https://access.redhat.com/) when selecting compatible versions for the target Camel 4.x environment.

### Migration differences from upstream Camel

Fuse migrations differ from general Camel upgrades in several ways:

1.  **Dependency management**: Fuse BOMs are replaced with upstream Camel BOMs or Red Hat Build of Apache Camel BOMs
    
2.  **Component versions**: Red Hat-patched component versions need mapping to upstream equivalents
    
3.  **OSGi to Spring Boot/Quarkus**: Karaf/OSGi deployments are migrated to standalone runtimes
    
4.  **Security configurations**: Fuse-specific security configurations (Jaas, etc.) are migrated to framework-native approaches
    

## Migration workflow

The Fuse migration pack follows the same workflow as other packs (see [Migration workflow](migration.md)), with Fuse-specific enhancements:

1.  **Detection**: Identifies Fuse 6.x or 7.x based on BOMs and version qualifiers
    
2.  **Analysis**: Catalogs Fuse-specific components, OSGi bundles, and Red Hat dependencies
    
3.  **Mapping**: Applies Fuse→Camel 4 component mappings
    
4.  **Migration**: Converts routes to YAML DSL, updates dependencies, removes OSGi configurations
    
5.  **Validation**: Verifies Red Hat component compatibility with target Camel version
    

## Common migration patterns

### Fuse 6.x to Camel 4 (Spring Boot)

```xml
<!-- Before: Fuse 6.x -->
<dependencies>
    <dependency>
        <groupId>org.apache.camel</groupId>
        <artifactId>camel-core</artifactId>
        <version>2.17.0.redhat-630xxx</version>
    </dependency>
</dependencies>
```

```xml
<!-- After: Camel 4.x -->
<dependencies>
    <dependency>
        <groupId>org.apache.camel.springboot</groupId>
        <artifactId>camel-spring-boot-starter</artifactId>
        <version>4.14.4</version>
    </dependency>
</dependencies>
```

### OSGi Blueprint to Spring Boot

Fuse 6.x and 7.x OSGi Blueprint XML is converted to Spring Boot Java configuration or YAML routes:

```xml
<!-- Before: OSGi Blueprint -->
<blueprint xmlns="http://www.osgi.org/xmlns/blueprint/v1.0.0">
    <camelContext id="fuseCamel">
        <route>
            <from uri="timer:tick"/>
            <to uri="log:output"/>
        </route>
    </camelContext>
</blueprint>
```

```yaml
# After: Camel YAML DSL
- route:
    id: fuseCamel-route-1
    from:
      uri: timer:tick
      steps:
        - to: log:output
```

## Known limitations

-   **Karaf features**: OSGi Karaf features are not automatically converted; deployment must be migrated to Spring Boot or Quarkus
    
-   **Fabric8 runtime**: Fabric8 service discovery and configuration management require manual migration to Kubernetes-native approaches
    
-   **Custom Fuse components**: Organization-specific Fuse extensions need manual review
    
-   **JBoss EAP integration**: Fuse-on-EAP deployments require separate migration strategy
    

## Example commands

Initialize Fuse project for migration:

```bash
cd my-fuse-project
camel-kit init --here --ai claude --source-platform fuse
```

Auto-detect Fuse vs upstream Camel:

```bash
camel-kit init --here --ai claude --source-platform auto
```

## Troubleshooting

**Q: Camel Kit detected my Fuse project as `camel-upgrade` instead of `fuse`**

A: If your project uses upstream Camel versions (without `redhat-` or `fuse-` qualifiers) but originated from Fuse, explicitly specify `--source-platform fuse` to get Fuse-specific handling.

**Q: Some Red Hat components are marked as unavailable**

A: Red Hat Build of Apache Camel may not support all legacy Fuse components. The migration analysis identifies alternative components or suggests manual migration paths.

## See also

-   [Migration workflow](migration.md)
    
-   [Apache Camel upgrade](migration-camel-upgrade.md) (for upstream Camel 2.x/3.x)
    
-   Red Hat documentation: [https://access.redhat.com/documentation/en-us/red\_hat\_fuse/](https://access.redhat.com/documentation/en-us/red_hat_fuse/)