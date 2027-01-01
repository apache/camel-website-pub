# Apache camel-k 2.2.0 Release

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

## New and Noteworthy

## Supported Java version

This version supports Java 17.

## Apache Camel K

| Download | Signature and checksum |
| --- | --- |
| [camel-k-client-2.2.0-linux-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-linux-amd64.tar.gz) (Linux AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-linux-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-linux-amd64.tar.gz.sha512) |
| [camel-k-client-2.2.0-linux-arm64.tar.gz](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-linux-arm64.tar.gz) (Linux ARM64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-linux-arm64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-linux-arm64.tar.gz.sha512) |
| [camel-k-client-2.2.0-darwin-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-darwin-amd64.tar.gz) (Darwin AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-darwin-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-darwin-amd64.tar.gz.sha512) |
| [camel-k-client-2.2.0-darwin-arm64.tar.gz](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-darwin-arm64.tar.gz) (Darwin ARM64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-darwin-arm64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-darwin-arm64.tar.gz.sha512) |
| [camel-k-client-2.2.0-windows-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-windows-amd64.tar.gz) (Windows AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-windows-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-client-2.2.0-windows-amd64.tar.gz.sha512) |
| [camel-k-sources-2.2.0.tar.gz](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-sources-2.2.0.tar.gz) (Sources) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-sources-2.2.0.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/2.2.0/camel-k-sources-2.2.0.tar.gz.sha512) |
| [sbom.json](https://archive.apache.org/dist/camel/camel-k/2.2.0/sbom.json) (SBOM) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/2.2.0/sbom.json.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/2.2.0/sbom.json.sha512) |

## Git tag checkout

Release is tagged with `v2.2.0` in the Git, to fetch it use:

```
git clone https://github.com/apache/camel-k.git
cd camel-k
git checkout v2.2.0
```

## Resolved issues

Here is a list of all the issues that have been resolved for this release

[#4971](https://github.com/apache/camel-k/issues/4971)

Native build fails with OpenAPI spec

[#4968](https://github.com/apache/camel-k/pull/4968)

feat(#4958): Supporting node selectors for the builder pod

[#4956](https://github.com/apache/camel-k/issues/4956)

Ability to override resources for the quarkus-native task

[#4916](https://github.com/apache/camel-k/issues/4916)

Component resolvable variables regression

[#4894](https://github.com/apache/camel-k/issues/4894)

Camel K offline error

[#4892](https://github.com/apache/camel-k/issues/4892)

Native image builds failing with dependencies from private repository

[#4861](https://github.com/apache/camel-k/issues/4861)

Bump kube dependencies to 1.27.7

[#4781](https://github.com/apache/camel-k/issues/4781)

Error log traces after integration error

[#4738](https://github.com/apache/camel-k/issues/4738)

(Re)Enable support for Kotlin DSL

[#4716](https://github.com/apache/camel-k/issues/4716)

Helm installation procedure does not support Knative

[#4519](https://github.com/apache/camel-k/issues/4519)

Test ARM64 architecture - operator and builder pods

[#3295](https://github.com/apache/camel-k/issues/3295)

Run without source code

## Keys

You can verify your download by following these [procedures](http://www.apache.org/info/verification.html) and using these [KEYS](https://www.apache.org/dist/camel/KEYS).