# Camel CLI - Dependencies and Vulnerabilities

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Which libraries your integration needs, and whether they are outdated or have known vulnerabilities (CVEs). The commands work with the files of an integration, and with a Maven project.

 
| Command | What it does |
| --- | --- |
| `camel dependency list` | [Lists](#_gathering_the_list_of_dependencies) the dependencies that your routes need |
| `camel dependency update` | [Adds](#_keeping_the_dependencies_of_a_project_up_to_date) missing ones to the `pom.xml` |
| `camel dependency audit` | [Finds](#_checking_dependencies_for_known_vulnerabilities) known vulnerabilities |
| `camel dependency outdated` | [Finds](#_checking_for_outdated_dependencies) newer versions, and versions that do not fit |
| `camel dependency copy` | [Copies](#_copying_dependency_jars) the JAR files to a folder |
| `camel dependency runtime` | Shows the runtime and the Camel version of a Maven project |
| `camel sbom` | [Writes](#_generating_sbom_report) a list of all libraries (SBOM) for your security tools |

## Which Dependencies You Need

List the Maven dependencies that your integration needs, the same that `camel export` puts in the `pom.xml`:

```bash
$ camel dependency list hello.camel.yaml
org.apache.camel:camel-main:4.25.0-SNAPSHOT
org.apache.camel:camel-timer:4.25.0-SNAPSHOT
org.apache.camel:camel-yaml-dsl:4.25.0-SNAPSHOT
```

The output is one `groupId:artifactId:version` per line. Use `--output=maven` for `<dependency>` elements to paste into a `pom.xml`, or `--output=jbang` for JBang `//DEPS` lines. Use `--runtime=spring-boot` or `--runtime=quarkus` for the dependencies of that runtime.

## Add Missing Dependencies

When you add a component to the routes of an exported project, `camel dependency update` adds its dependency to the `pom.xml` (it also updates the `//DEPS` lines of a JBang Java file, see [Updating dependencies](camel-jbang-devtools.md#_updating_dependencies)):

```bash
$ camel dependency update pom.xml
Updating pom.xml with 1 dependency added
```

By default it only adds dependencies. With `--scan-routes`, it syncs the Camel dependencies (`org.apache.camel*`) with the routes: it adds the missing ones, and removes those that no route uses anymore. Other dependencies are kept, and so are the core dependencies of the runtime and the Camel dependencies of another scope than `compile` (such as `camel-test-junit6`). With only the `pom.xml` given, the routes are the source files of the project (`src/main/java` and `src/main/resources`):

```bash
$ camel dependency update pom.xml --scan-routes
Updating pom.xml with 1 dependency removed
```

Give route files with the `pom.xml` to scan only those:

```bash
$ camel dependency update pom.xml src/main/resources/camel/*.yaml --scan-routes
```

`camel dependency runtime` tells the runtime and the Camel version of a Maven project, such as one you did not export yourself:

```bash
$ camel dependency runtime pom.xml
Runtime: main
Camel Version: 4.25.0-SNAPSHOT
```

Add `--json` for a script or an AI agent.

## Find Vulnerabilities

Check the dependencies of your integration, with the ones they bring in, for known vulnerabilities (CVEs). Every JAR is checked against [OSV.dev](https://osv.dev), and the Camel JARs against the Apache Camel security advisories:

```bash
camel dependency audit
 SEVERITY  SCORE  CVE             ARTIFACT                               FIX     VIA           USED  SUMMARY
 CRITICAL    9.8  CVE-2022-42889  org.apache.commons:commons-text:1.9    1.10.0                      Arbitrary code execution in Apache Commons Text
 HIGH        8.3  CVE-2022-1471   org.yaml:snakeyaml:1.33                2.0                         SnakeYaml Constructor Deserialization Remote Code Executi…
 MEDIUM      6.5  CVE-2025-48924  org.apache.commons:commons-lang3:3.11  3.18.0  commons-text        Apache Commons Lang is vulnerable to Uncontrolled Recursi…

3 vulnerabilities in 3 of 27 dependencies of the project (1 CRITICAL, 1 HIGH, 1 MEDIUM)
```

-   **FIX** is the version to upgrade to. For a library of Camel, it is the Camel release.
    
-   **VIA** is the dependency chain that brings the JAR in, such as `camel-kafka > kafka-clients`; empty when the project declares it itself.
    
-   **USED** is `yes` when the routes have an endpoint of the Camel component that brings the JAR in, and `no` when they have none; empty when no component brings it in.
    

 
| Option | What it does |
| --- | --- |
| `--by-artifact` | One line for each library, with the version that fixes all its CVEs. Good to see what to upgrade |
| `--integration=<name or pid>` | Checks the libraries of an integration that runs, and not those of the files |
| `--severity=high` | Lists only the ones with this severity or worse |
| `--json` | Output for a script or an AI agent |

The CVE Audit screen of the [Camel TUI](camel-jbang-tui.md) shows the same for a running integration, and explains a vulnerability with AI.

### In Your CI/CD Pipeline

The command exits with 1 when it finds something, so your job fails.

 
| Option | The job fails |
| --- | --- |
| None | With any vulnerability |
| `--fail-on=high` | With severity high or critical. `--fail-on=none` never fails |
| `--fail-on-error` | Also when the check itself was not possible, such as when OSV.dev is down. Otherwise you get a warning, and only the advisories of Camel are checked |

For a Maven build, there is also the goal [camel-report:audit](camel-report-maven-plugin.md#_camel_reportaudit). It writes a SARIF report too.

### Without Internet, or Without Telling Anybody

By default, the command sends the names and versions of all your libraries to OSV.dev, also of the internal ones of your company. With `--osv-database`, it sends nothing. It downloads all vulnerabilities of Maven libraries, in a file of about 10 MB, and compares them on your machine:

```bash
camel dependency audit --osv-database
```

The file is in `~/.camel/osv`, and is updated once a day. The result is the same.

A machine without internet can take the file from the repository manager of your company, or from its disk:

```bash
camel dependency audit --osv-database-url=https://nexus.corp.com/repository/osv/Maven/all.zip
camel dependency audit --osv-database-url=/opt/osv/all.zip
```

In the repository manager, make a proxy for `[https://osv-vulnerabilities.storage.googleapis.com/Maven/all.zip](https://osv-vulnerabilities.storage.googleapis.com/Maven/all.zip)`.

### The Advisories of Camel

The Camel CLI knows the security advisories of Camel up to its own release. Once a day, it gets the newer ones from [GitHub](https://github.com/apache/camel-website/tree/main/content/security), and keeps them in `~/.camel/advisories`. It sends nothing about your project.

 
| When | Do this |
| --- | --- |
| The machine cannot reach GitHub | Keep a copy of `camel-security-advisories.json` from the Camel catalog in your company, and name it with `--advisories-url`, as an address or a file |
| A shared CI machine gets the error that it asks GitHub too often | Set the environment variable `GITHUB_TOKEN` |
| You want only the advisories that come with the Camel CLI, and nothing from the internet | `--offline` |

### Behind a Proxy

The command uses the first of these that it finds:

1.  The active proxy in `~/.m2/settings.xml`, or the file of `--maven-settings`, with its user and its password, which can be encrypted.
    
2.  The environment variables `HTTPS_PROXY`, `HTTP_PROXY` and `NO_PROXY`, such as `HTTPS_PROXY=http://user:secret@proxy.corp.com:3128`.
    
3.  The settings of Java, such as `JAVA_OPTS="-Dhttps.proxyHost=proxy.corp.com -Dhttps.proxyPort=3128"`.
    

## Find Outdated Dependencies

List the dependencies with a newer release, and those whose version does not fit the Camel version:

```bash
camel dependency outdated
Camel 4.25.0-SNAPSHOT (not released)

 ARTIFACT                         VERSION  CAMEL  STATUS    NEWER  LATEST
 org.apache.commons:commons-text  1.9                              1.15.0
 org.snakeyaml:snakeyaml-engine   2.9      3.2    override         3.2 (major)
 org.yaml:snakeyaml               1.33                             2.7 (major)

3 of 8 dependencies of the project to look at (1 override, 3 with a newer release)
```

The first line tells where the Camel version stands, from the known releases in the Camel catalog. On Camel 4.18.1 it reads:

```text
Camel 4.18.1 LTS, end of life 2027-02-16 · newer on this line: 4.18.5 · latest LTS: 4.22.2 · latest: 4.23.0
```

The libraries of Camel belong together, so they are not listed one by one. Upgrade Camel instead, see [Versions and Upgrades](camel-jbang-upgrade.md).

 
| Column | What it says |
| --- | --- |
| CAMEL | The version that Camel brings of this library, or nothing when it does not |
| NEWER | The newest version with the same major and minor number, such as 3.2.9 for 3.2.1 |
| LATEST | The newest version, with `(major)` when it is another major version |
| STATUS | See below | 
| Status | What it means |
| --- | --- |
| `override` | Your project sets another version than the one that Camel brings. It may not work with this Camel version |
| `mixed` | A Camel library of another Camel version. Use the same version for all |
| `conflict` | The library is loaded twice, or in another version than in your project. Only with `--integration` |
| `managed` | The same version as Camel brings. All is well | 
| Option | What it does |
| --- | --- |
| `--integration=<name or pid>` | Checks the libraries of an integration that runs |
| `--transitive` | Also lists the libraries that your dependencies bring in |
| `--all` | Lists all, and not only those with something to say |
| `--offline` | Does not look for newer versions |
| `--json` | Output for a script or an AI agent |

The command exits with 1 when there is something to do. `--fail-on` says what that is: `any` newer version (the default), `patch` for a newer one with the same major and minor number, `status` for only the statuses above, or `none`.

The newer versions come from the repositories of your Maven settings. The Maven Dependencies screen of the [Camel TUI](camel-jbang-tui.md) shows the same.

## A List of All Libraries (SBOM)

Some security tools and customers want a Software Bill of Materials (SBOM) of your application:

```bash
camel sbom
camel sbom --sbom-format=spdx
camel sbom --sbom-output-format=xml --output-directory=target --output-name=acme-sbom
camel sbom --runtime=quarkus
```

The command exports the integration to a temporary project and runs the CycloneDX or SPDX Maven plugin on it, so it needs Apache Maven (`mvn`) in the `PATH`. By default it writes `sbom.json` in CycloneDX format, for the Camel Main runtime, in the current directory.

 
| Option | Description |
| --- | --- |
| `--sbom-format` | `cyclonedx` (default) or `spdx`. |
| `--sbom-output-format` | `json` (default) or `xml` (RDF/XML for SPDX). |
| `--output-directory` | The directory to write the SBOM to (default: the current directory). |
| `--output-name` | The name of the SBOM file, without extension (default `sbom`). |
| `--cyclonedx-plugin-version` | The version of the CycloneDX Maven plugin to use. |
| `--spdx-plugin-version` | The version of the SPDX Maven plugin to use. |

`camel sbom` also takes the options of `camel export`, such as `--runtime` and `--dep`.

## Copy the JAR Files

Copy all libraries to the folder `lib`, or to the one of `--output-directory`. Each library is there in one version:

```bash
camel dependency copy
```