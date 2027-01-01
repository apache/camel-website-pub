# Apache camel-k 2.12.0 Release

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

## New and Noteworthy

## Supported Java version

This version supports Java 17 and 21.

## Apache Camel K

| Download | Signature and checksum |
| --- | --- |
| [camel-k-client-2.12.0-linux-amd64.tar.gz](https://www.apache.org/dyn/closer.lua/camel/camel-k/2.12.0/camel-k-client-2.12.0-linux-amd64.tar.gz) (Linux AMD64 CLI) | [PGP Signature](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-linux-amd64.tar.gz.asc), [SHA512 Checksum](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-linux-amd64.tar.gz.sha512) |
| [camel-k-client-2.12.0-linux-arm64.tar.gz](https://www.apache.org/dyn/closer.lua/camel/camel-k/2.12.0/camel-k-client-2.12.0-linux-arm64.tar.gz) (Linux ARM64 CLI) | [PGP Signature](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-linux-arm64.tar.gz.asc), [SHA512 Checksum](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-linux-arm64.tar.gz.sha512) |
| [camel-k-client-2.12.0-darwin-amd64.tar.gz](https://www.apache.org/dyn/closer.lua/camel/camel-k/2.12.0/camel-k-client-2.12.0-darwin-amd64.tar.gz) (Darwin AMD64 CLI) | [PGP Signature](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-darwin-amd64.tar.gz.asc), [SHA512 Checksum](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-darwin-amd64.tar.gz.sha512) |
| [camel-k-client-2.12.0-darwin-arm64.tar.gz](https://www.apache.org/dyn/closer.lua/camel/camel-k/2.12.0/camel-k-client-2.12.0-darwin-arm64.tar.gz) (Darwin ARM64 CLI) | [PGP Signature](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-darwin-arm64.tar.gz.asc), [SHA512 Checksum](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-darwin-arm64.tar.gz.sha512) |
| [camel-k-client-2.12.0-windows-amd64.tar.gz](https://www.apache.org/dyn/closer.lua/camel/camel-k/2.12.0/camel-k-client-2.12.0-windows-amd64.tar.gz) (Windows AMD64 CLI) | [PGP Signature](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-windows-amd64.tar.gz.asc), [SHA512 Checksum](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-windows-amd64.tar.gz.sha512) |
| [camel-k-sources-2.12.0.tar.gz](https://www.apache.org/dyn/closer.lua/camel/camel-k/2.12.0/camel-k-sources-2.12.0.tar.gz) (Sources) | [PGP Signature](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-sources-2.12.0.tar.gz.asc), [SHA512 Checksum](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-sources-2.12.0.tar.gz.sha512) |
| [sbom.json](https://www.apache.org/dyn/closer.lua/camel/camel-k/2.12.0/sbom.json) (SBOM) | [PGP Signature](https://downloads.apache.org/camel/camel-k/2.12.0/sbom.json.asc), [SHA512 Checksum](https://downloads.apache.org/camel/camel-k/2.12.0/sbom.json.sha512) |

## Git tag checkout

Release is tagged with `v2.12.0` in the Git, to fetch it use:

```
git clone https://github.com/apache/camel-k.git
cd camel-k
git checkout v2.12.0
```

## Resolved issues

Here is a list of all the issues that have been resolved for this release

[#7005](https://github.com/apache/camel-k/issues/7005)

Release 2.12.0

[#6983](https://github.com/apache/camel-k/issues/6983)

Container trait: defaultContainerRunAsNonRoot should default to true

[#6981](https://github.com/apache/camel-k/issues/6981)

Manage watched resources deleted after operator startup

[#6973](https://github.com/apache/camel-k/issues/6973)

Add NATS JetStream automatic scaler

[#6965](https://github.com/apache/camel-k/issues/6965)

Introducing concurrency vars

[#6898](https://github.com/apache/camel-k/issues/6898)

Add a condition and a kubebuilder flag for \`CamelMonitor\` resources

[#6874](https://github.com/apache/camel-k/issues/6874)

Make the Git username configurable for builds from Git (spec.git.username)

[#6859](https://github.com/apache/camel-k/issues/6859)

Add a \`NetworkPolicy\` for apps exposing a \`Service\`

[#6854](https://github.com/apache/camel-k/issues/6854)

TestGenerateKeystore may fail with different JDK versions

[#6843](https://github.com/apache/camel-k/issues/6843)

Merge RootCmdOptions.RootContext and Context into a single field

[#6837](https://github.com/apache/camel-k/issues/6837)

Provide Artemis Queue Pipe binding support

[#6836](https://github.com/apache/camel-k/issues/6836)

Drop support for synthetic Kits

[#6829](https://github.com/apache/camel-k/issues/6829)

Drop support for \`kamel run --dev/--sync\`

[#6828](https://github.com/apache/camel-k/issues/6828)

Drop support for deprecated Synthetic Integrations

[#6814](https://github.com/apache/camel-k/issues/6814)

Bump lint to 2.13

[#6812](https://github.com/apache/camel-k/issues/6812)

Bump crypto to fix security warn

[#6811](https://github.com/apache/camel-k/issues/6811)

Bump controller runtime and kube dependencies

[#6806](https://github.com/apache/camel-k/issues/6806)

Drop 2.9 CLI deprecated commands

[#6805](https://github.com/apache/camel-k/issues/6805)

Drop 2.9 deprecated traits

[#6804](https://github.com/apache/camel-k/issues/6804)

Knative Service forward Camel Monitor operator label

[#6800](https://github.com/apache/camel-k/issues/6800)

Flag to skip the \`camel-observability-services\` dependency

[#6797](https://github.com/apache/camel-k/issues/6797)

Disable enableServiceLinks on the operator and builder pods

[#6787](https://github.com/apache/camel-k/issues/6787)

A failed integration because missing registry secret does not show the error reason

[#6779](https://github.com/apache/camel-k/issues/6779)

Default operator metrics secure by default

[#6776](https://github.com/apache/camel-k/issues/6776)

Default IntegrationProfile

[#6769](https://github.com/apache/camel-k/issues/6769)

Rework upgrade test

[#6758](https://github.com/apache/camel-k/issues/6758)

Operator dev profile to include registry

[#6757](https://github.com/apache/camel-k/issues/6757)

Use secure registry setting in test

[#6707](https://github.com/apache/camel-k/pull/6707)

Kamel CLI wait-for-build

[#6706](https://github.com/apache/camel-k/issues/6706)

Add wait-for-build to Kamel CLI

## Keys

You can verify your download by following these [procedures](http://www.apache.org/info/verification.html) and using these [KEYS](https://www.apache.org/dist/camel/KEYS).