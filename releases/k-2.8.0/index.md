# Apache camel-k 2.8.0 Release

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

## New and Noteworthy

## Supported Java version

This version supports Java 17 and 21.

## Apache Camel K

| Download | Signature and checksum |
| --- | --- |
| [camel-k-client-2.8.0-linux-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-linux-amd64.tar.gz) (Linux AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-linux-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-linux-amd64.tar.gz.sha512) |
| [camel-k-client-2.8.0-linux-arm64.tar.gz](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-linux-arm64.tar.gz) (Linux ARM64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-linux-arm64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-linux-arm64.tar.gz.sha512) |
| [camel-k-client-2.8.0-darwin-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-darwin-amd64.tar.gz) (Darwin AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-darwin-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-darwin-amd64.tar.gz.sha512) |
| [camel-k-client-2.8.0-darwin-arm64.tar.gz](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-darwin-arm64.tar.gz) (Darwin ARM64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-darwin-arm64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-darwin-arm64.tar.gz.sha512) |
| [camel-k-client-2.8.0-windows-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-windows-amd64.tar.gz) (Windows AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-windows-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-client-2.8.0-windows-amd64.tar.gz.sha512) |
| [camel-k-sources-2.8.0.tar.gz](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-sources-2.8.0.tar.gz) (Sources) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-sources-2.8.0.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/2.8.0/camel-k-sources-2.8.0.tar.gz.sha512) |
| [sbom.json](https://archive.apache.org/dist/camel/camel-k/2.8.0/sbom.json) (SBOM) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/2.8.0/sbom.json.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/2.8.0/sbom.json.sha512) |

## Git tag checkout

Release is tagged with `v2.8.0` in the Git, to fetch it use:

```
git clone https://github.com/apache/camel-k.git
cd camel-k
git checkout v2.8.0
```

## Resolved issues

Here is a list of all the issues that have been resolved for this release

[#6262](https://github.com/apache/camel-k/issues/6262)

Release 2.8.0

[#6248](https://github.com/apache/camel-k/issues/6248)

Add a generic \`container.ports\` parameter

[#6247](https://github.com/apache/camel-k/issues/6247)

Container expose parameter required also to create a container port

[#6226](https://github.com/apache/camel-k/issues/6226)

Deprecate Pod trait

[#6224](https://github.com/apache/camel-k/issues/6224)

Sidecar container example

[#6222](https://github.com/apache/camel-k/issues/6222)

Upgrade controller-runtime to 0.21.0

[#6218](https://github.com/apache/camel-k/issues/6218)

Custom component usage

[#6201](https://github.com/apache/camel-k/issues/6201)

Include a Camel trait parameter to skip the catalog validation

[#6200](https://github.com/apache/camel-k/issues/6200)

Infra setting flakiness

[#6199](https://github.com/apache/camel-k/issues/6199)

InitContainers feature

[#6192](https://github.com/apache/camel-k/issues/6192)

Use \`t.TempDir()\` in unit test

[#6174](https://github.com/apache/camel-k/issues/6174)

Upgrade Kubernetes dependencies to 0.33

[#6135](https://github.com/apache/camel-k/issues/6135)

Integration git branch option

[#6123](https://github.com/apache/camel-k/issues/6123)

Agent trait development

[#5912](https://github.com/apache/camel-k/issues/5912)

Flaky TestRunCronExample

[#5854](https://github.com/apache/camel-k/issues/5854)

Use Kamelet catalog CRD

[#5762](https://github.com/apache/camel-k/issues/5762)

Drop Spectrum publishing strategy support

## Keys

You can verify your download by following these [procedures](http://www.apache.org/info/verification.html) and using these [KEYS](https://www.apache.org/dist/camel/KEYS).