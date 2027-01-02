# Camel CLI - Installation Options

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The installer script is the standard way to install the Camel CLI (see [Getting Started](camel-jbang-getting-started.md)). This page covers the other choices: installing a specific version, pinning the version of a project, the container image, and installing with JBang.

 
| You want to | Use |
| --- | --- |
| The latest release | The installer script, without options |
| An LTS release, a release line, or one exact version | [The installer script with `--version`](#_installing_a_specific_version) |
| Everyone on a project to use the same version | [The Camel Wrapper](#_pinning_the_version_of_a_project_the_camel_wrapper) |
| A machine without internet access | [The distribution from Maven Central](#_downloading_the_distribution) |
| No Java on the machine, or a CI job | [The container image](#_container_image) |
| To keep using JBang | [JBang](#_installing_with_jbang) |

## Installing a specific version

The installer script installs the latest Camel release by default. The latest release can be newer than the current LTS release; if you need an LTS version, for example because a plugin you use does not support the latest release yet, install it explicitly.

The installer script (Linux, macOS and Windows) accepts an exact version, a release line or `LTS`:

```bash
curl -fsSL https://camel.apache.org/install.sh | sh -s -- --version 4.22.2   # exactly 4.22.2
curl -fsSL https://camel.apache.org/install.sh | sh -s -- --version 4.22     # newest 4.22.x
curl -fsSL https://camel.apache.org/install.sh | sh -s -- --version LTS      # newest LTS release
```

On Windows, download `install.ps1` and run it with `-Version 4.22.2`, `-Version 4.22` or `-Version LTS`. Run `camel version` to check the installed version.

The value is recorded as a pin: `camel self-update` never moves an exact version, and moves a release line or `LTS` pin only to the newest release of that line or the newest LTS release. The CLI is never upgraded behind your back: it changes only when you run `camel self-update` or the installer. See [Installing the Camel CLI Launcher](camel-jbang-launcher-install.md) for details.

### Installed CLI version and the Camel version used to run

The installed version is the version of the Camel CLI itself, shown by `camel version`, and integrations run with that same Camel version. To run integrations with another Camel version, install another CLI version.

## Pinning the version of a project: the Camel Wrapper

Like the Maven Wrapper, the Camel Wrapper adds scripts to your project that run one Camel CLI version, so everyone who works on the project uses the same version, without installing it:

```bash
$ camel wrapper --camel-version=4.24.0
Apache Camel wrapper installed successfully.
  Camel version: 4.24.0
  Properties: /path/to/project/.camel/camel-wrapper.properties
  Unix script: /path/to/project/camel
  Windows script: /path/to/project/camel.cmd

You can now use ./camel instead of camel to run with the pinned version.
```

Without `--camel-version`, it pins the version of the Camel CLI that runs the command. Commit the `camel` and `camel.cmd` scripts and the `.camel/camel-wrapper.properties` file with the project. The first run of `./camel` downloads the Camel CLI Launcher of that version from Maven Central into `~/.camel/wrapper`:

```bash
$ ./camel version
Downloading Camel Launcher 4.24.0...
Camel Launcher 4.24.0 downloaded successfully.
Camel CLI version: 4.24.0
```

> **Tip**
> `camel export` can add the wrapper scripts to an exported Camel Main project too, with `camel.jbang.camelWrapper=true` (see [Configuration](camel-jbang-configuration.md)).

## Downloading the distribution

The [Camel CLI Launcher](camel-jbang-launcher.md) distribution, which the installer script installs, can also be downloaded from Maven Central and unpacked by hand, for example on a machine without internet access.

## Container image

The Camel CLI is also available as a container image (`apache/camel-jbang` on Docker Hub), see [Container Image](camel-jbang-container.md).

## Installing with JBang

If you already use [JBang](https://www.jbang.dev/), you can install the Camel CLI with it instead. The installer script is the recommended way, as it needs no other tool than Java.

```bash
jbang app install camel@apache/camel
```

### Pinning a version with JBang

By default, `jbang app install` installs the latest Camel release. To pin a specific version (for example 4.22.2):

```bash
jbang app install --force --fresh -Dcamel.jbang.version=4.22.2 \
    -Dcamel-kamelets.version=4.22.2 camel@apache/camel
```

The `--force` and `--fresh` flags ensure JBang bypasses its download cache.

JBang occasionally checks upstream sources and may auto-update the installed CLI. For a stable, repeatable installation, install from a version-tagged catalog, so JBang does not pull a newer version:

```bash
CAMEL_VERSION="4.18.0"
CAMEL_TAG="camel-${CAMEL_VERSION}"
CAMEL_JBANG_CATALOG_URL="https://raw.githubusercontent.com/apache/camel/${CAMEL_TAG}/jbang-catalog.json"

jbang app install --force --fresh \
  -Dcamel.jbang.version="${CAMEL_VERSION}" \
  -Dcamel-kamelets.version="${CAMEL_VERSION}" \
  camel@"${CAMEL_JBANG_CATALOG_URL}"
```

For a fully offline environment, download [`CamelJBang.java`](https://github.com/apache/camel/blob/main/dsl/camel-jbang/camel-jbang-main/dist/CamelJBang.java), set the Camel version you want in it, and install from the local file with `jbang app install CamelJBang.java`. The file can be deleted after installation.

### Running another Camel version with JBang

A Camel CLI installed with JBang can run integrations with another Camel version without changing the installed CLI, with `camel run --camel-version=X.Y.Z` or `camel version set X.Y.Z`.

> **Important**
> Use the same Camel version as the Camel CLI. An older Camel version with `--camel-version` is supported on a best-effort basis only: not everything works with it, and such problems are not always fixed. For an older Camel version, install the Camel CLI of that version.

## Kamelets version

The Camel CLI loads the Kamelets of the Apache Camel Kamelets release of its own Camel version. To use another release, set `--kamelets-version` on `camel run` and `camel export`, or set it once as a default:

```bash
camel config set kamelets-version=4.24.0
```