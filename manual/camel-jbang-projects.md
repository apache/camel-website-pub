# Camel CLI - Export to Maven

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

You try an integration with `camel run`, and once it works, you want it as a regular Maven project: in source control, built by your CI/CD pipeline, and run on Spring Boot, Quarkus or Camel Main. `camel export` makes this project from your files.

![From prototype to production: camel export turns the files that camel run ran into a Maven project for Camel Main, Spring Boot or Quarkus, which builds into a JAR or a container image; camel kubernetes export makes a Maven project with Eclipse JKube that deploys to a Kubernetes cluster, and camel kubernetes run does all these steps in one command](_images/camel-cli-export-flow.svg)

Once you have the project, other commands of the Camel CLI help you to keep it healthy:

 
| You want to | See |
| --- | --- |
| Add a missing dependency, or find outdated and vulnerable ones | [Dependencies and Vulnerabilities](camel-jbang-dependencies.md) |
| Upgrade Camel, or see what an upgrade brings | [Versions and Upgrades](camel-jbang-upgrade.md) |
| Make routes from an OpenAPI or WSDL file | [Generate Routes and Code](camel-jbang-generate.md) |
| Add more commands to the Camel CLI | [Plugins](camel-jbang-plugins.md) |

## Export a Project

Choose the runtime, and give your project a name, which is its Maven `groupId:artifactId:version`:

```bash
camel export . --runtime=camel-main --gav=com.foo:acme:1.0 --dir=../acme
camel export . --runtime=spring-boot --gav=com.foo:acme:1.0 --dir=../acme
camel export . --runtime=quarkus --gav=com.foo:acme:1.0 --dir=../acme
```

Then build and run it. The Maven Wrapper comes with the project, so you do not need Maven:

```bash
cd ../acme
./mvnw package
```

The `readme.md` of the project tells how to run it, and how to build a container image.

### What Is in the Project

For example, a Camel Main project with one YAML route has:

```text
.camel-export
.mvn/wrapper/maven-wrapper.jar
.mvn/wrapper/maven-wrapper.properties
AGENTS.md
mvnw
mvnw.cmd
pom.xml
readme.md
src/main/docker/Dockerfile
src/main/java/com/foo/acme/CamelApplication.java
src/main/resources/application.properties
src/main/resources/camel/hello.camel.yaml
src/main/resources/log4j2.properties
```

`AGENTS.md` tells an AI coding assistant how to work on the project: where to find the Camel documentation, and how to build and run it.

## Which Files Are Exported

 
| Command | What is exported |
| --- | --- |
| `camel export .` | All files of this folder and the folders below it, as `camel run .` runs them |
| `camel export Foo.java bar.xml` | Only these files, and `application.properties`. So you can make several projects from one folder |
| `camel export` | The files of your last `camel run` in this folder, or else all files |

These folders are left out: hidden folders, `target`, `test`, and folders with a Maven or Gradle project of their own. Leave out more with `--exclude`, such as `camel export . --exclude='old/**'`.

All routes of the project are in the folder `src/main/resources/camel`. So two files with routes cannot have the same name. The export then fails, and tells you which ones to rename.

When you have added a component to a route since your last `camel run`, use `camel export .`, as the dependencies are those of the last run otherwise.

## Schemas, Scripts and Other Files

Files that your routes name are exported too, with their folder. For example, `resource:classpath:map/hello.groovy` is then in `src/main/resources/map/hello.groovy`. This also works for the files that these files name, such as another stylesheet, or a type of an OpenAPI file.

When a name is made while the route runs, such as `classpath:map/${header.name}.groovy`, Camel cannot know the files. Then include the whole folder:

```bash
camel export --resource-dir=map
camel export --resource-dir=soap,wsdl
camel export --resource-dir=../shared/schemas
```

Each folder is below `src/main/resources`, with all folders in it. Of a path with `..`, only the last name is used, here `schemas`. You cannot use an absolute path, and there can be at most 1000 files.

## Export Again

When you export to the same folder again, the whole folder is replaced, **also your changes**. Camel knows it by the file `.camel-export` in it. So export only once, and then work in the project.

A folder with files that are not from an export is never deleted. The export then fails, unless you use `--clean-dir`. Without `--dir`, the project is made in the current folder, and nothing is deleted.

## Options

The options you use most:

 
| Option | Description |
| --- | --- |
| `--runtime` | `camel-main`, `spring-boot` or `quarkus`. |
| `--gav` | The Maven `groupId:artifactId:version` of the project. The package of the Java files is computed from it. |
| `--dir` | The directory to export to (default: the current directory). |
| `--packaging` | `jar` (default) or `war` (Spring Boot only), see [below](#_packaging_a_spring_boot_application_as_a_war). |
| `--java-version` | The Java version of the project (`21` by default, or `25`). |
| `--dep` | Add a dependency: `camel:kafka`, or `mvn:groupId:artifactId:version`. |
| `--profile` | The profile whose `application-<profile>.properties` is exported (not with Quarkus). |
| `--main-classname` | The name of the main class of a Camel Main project (default `CamelApplication`). |
| `--package-name` | The package of the Java files, instead of the one computed from the GAV; `false` for no package. |
| `--docker` | Include the Docker files in `src/main/docker` (default `true`). |
| `--maven-wrapper` | Include the Maven Wrapper (`mvnw`) (default `true`). |
| `--camel-wrapper` | Include the Camel Wrapper (default `false`), see [below](#_exporting_with_the_camel_wrapper). |
| `--hawtio` | Include the [Hawtio](https://hawt.io/) web console (Spring Boot and Quarkus only); `--hawtio-version` sets its version. |
| `--groovy-pre-compiled` | Include the Groovy classes that `camel run` compiled, so they are not compiled at startup (Camel Main only). |
| `--resource-dir` | Directories of resource files to include, see [above](#_including_files_in_subfolders). |
| `--parent-pom` | The parent POM of the project, see [below](#_exporting_with_a_parent_pom). |
| `--dry-run` | Show what would be exported, without writing files. |
| `--quiet` | Print only errors. |
| `--clean-dir` | Delete the files of the export directory first (use with care). |

You can set the options in `application.properties` too, such as `camel.jbang.gav`, so that you do not need to give them each time. See [Configuration](camel-jbang-configuration.md).

The options that are `true` by default are turned off with `=false`, such as `--docker=false --maven-wrapper=false`.

> **Tip**
> Run `camel export --help` for all options, and see the [camel export](jbang-commands/camel-jbang-export.md) command reference.

To find the dependencies, the export starts your integration for a moment, without running the routes. It uses the profile of `--profile`, or else `dev`. When a component is only used in `application-prod.properties`, export with `--profile=prod`.

## Packaging a Spring Boot application as a WAR

To deploy to your own Tomcat 11, make a WAR file:

```bash
camel export . --runtime=spring-boot --packaging=war --gav=com.foo:acme:1.0-SNAPSHOT \
    --dir=../acme
cd ../acme
./mvnw package
cp target/acme-1.0-SNAPSHOT.war "$CATALINA_BASE/webapps/"
```

The name of the file is a part of the address of your application. Name it `ROOT.war` to have it at `/`.

To try it before, `camel run --runtime=spring-boot --packaging=war` runs it with a Tomcat of its own. WAR files are only for Spring Boot, and come without the files for Docker.

## Exporting with a parent POM

When your company has a parent POM with its versions and plugins, use it in your project:

```bash
camel export . --runtime=quarkus --gav=com.foo:acme:1.0-SNAPSHOT \
    --parent-pom=com.ourorg:camel-parent:1.0
```

Or in `application.properties`:

```properties
camel.jbang.parentPom=com.ourorg:camel-parent:1.0
```

For Spring Boot, it is used instead of `spring-boot-starter-parent`. The versions of Spring Boot are still managed, by its BOM.

## Exporting with the Camel Wrapper

With the Camel Wrapper, everybody uses the same version of the Camel CLI in this project, and nobody has to install it. It works like the Maven Wrapper:

```bash
camel export . --runtime=spring-boot --gav=com.foo:acme:1.0-SNAPSHOT \
    --dir=../acme --camel-wrapper
```

Then use `./camel` in the project, and not `camel`. The version is in `.camel/camel-wrapper.properties`.

To add the Camel Wrapper to a project that exists already, run `camel wrapper` in it:

```bash
camel wrapper
camel wrapper --camel-version=4.22.3 --command-name=camelw
camel wrapper --repo-url=https://nexus.corp.com/repository/maven-public
```

-   `--camel-version` pins another version than the one of the CLI.
    
-   `--command-name` names the scripts: `camel` (default) or `camelw`, so they do not shadow a `camel` command on the `PATH`.
    
-   `--repo-url` is the Maven repository the scripts download the Camel Launcher from (default Maven Central), such as the repository manager of your company.
    
-   `--dir` installs the wrapper in another directory than the current one.
    

## A Java Agent

With Camel Main, the project can have a Java agent, such as the one of OpenTelemetry. Name it with `agent:` in `application.properties`:

```properties
camel.jbang.dependencies=camel:opentelemetry2,agent:io.opentelemetry.javaagent:opentelemetry-javaagent:2.34.0
```

The export saves it in the folder `agent` of the project. Give it to Java when you start your application:

```bash
java -javaagent:agent/opentelemetry-javaagent-2.34.0.jar -jar target/acme-1.0-SNAPSHOT.jar
```

## JMX and the Camel CLI

Commands such as `camel ps` and `camel get` do not see an exported application, and it has no JMX. To have them, add these dependencies:

```bash
camel export . --runtime=quarkus --gav=com.foo:acme:1.0-SNAPSHOT \
    --dep=camel:management,camel:cli-connector
```

## Exporting from Java

**Since Camel 4.24 (preview)**

Tools that create Camel projects, such as an IDE or a visual designer, can export (and run) from Java instead of running the `camel` command:

```java
ExportRequest request = new ExportRequest();
request.files.add("hello.camel.yaml");
request.runtime = RuntimeType.main; // or springBoot, quarkus
request.exportDir = "target/hello";

int exit = new ProjectExporter().export(request);
```

See [Java API for Export and Run](camel-jbang-java-api.md) for the export and run API of the `camel-jbang-run` module.

## When the Export Fails

-   Use `--verbose` and `--logging` to see what it does. The log is also in `~/.camel/camel-export.log`.
    
-   When your own Java code cannot be started without its environment, use `--ignore-loading-error`. Then check the dependencies in the `pom.xml`, as some can be missing.