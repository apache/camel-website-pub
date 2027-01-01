# Apache camel-k 1.6.0 Release

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

## New and Noteworthy

## Supported Java version

This version supports Java 11.

## Apache Camel K

| Download | Signature and checksum |
| --- | --- |
| [camel-k-client-1.6.0-linux-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-linux-amd64.tar.gz) (Linux AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-linux-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-linux-amd64.tar.gz.sha512) |
| [camel-k-client-1.6.0-linux-arm64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-linux-arm64.tar.gz) (Linux ARM64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-linux-arm64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-linux-arm64.tar.gz.sha512) |
| [camel-k-client-1.6.0-darwin-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-darwin-amd64.tar.gz) (Darwin AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-darwin-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-darwin-amd64.tar.gz.sha512) |
| [camel-k-client-1.6.0-darwin-arm64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-darwin-arm64.tar.gz) (Darwin ARM64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-darwin-arm64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-darwin-arm64.tar.gz.sha512) |
| [camel-k-client-1.6.0-windows-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-windows-amd64.tar.gz) (Windows AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-windows-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-client-1.6.0-windows-amd64.tar.gz.sha512) |
| [camel-k-sources-1.6.0.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-sources-1.6.0.tar.gz) (Sources) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-sources-1.6.0.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.6.0/camel-k-sources-1.6.0.tar.gz.sha512) |

## Git tag checkout

Release is tagged with `v1.6.0` in the Git, to fetch it use:

```
git clone https://github.com/apache/camel-k.git
cd camel-k
git checkout v1.6.0
```

## Resolved issues

Here is a list of all the issues that have been resolved for this release

[#2616](https://github.com/apache/camel-k/issues/2616)

Numeric values are not properly encoded in KameletBindings

[#2591](https://github.com/apache/camel-k/issues/2591)

Release 1.6.0

[#2580](https://github.com/apache/camel-k/pull/2580)

Reworked logging trait dependencies

[#2541](https://github.com/apache/camel-k/issues/2541)

Evaluate/Cleanup logging trait dependency

[#2523](https://github.com/apache/camel-k/issues/2523)

camel-k-integration override provided groupId name in Kafka component

[#2486](https://github.com/apache/camel-k/issues/2486)

kamelet binding: make it scalable ?

[#2480](https://github.com/apache/camel-k/issues/2480)

kamel bind -o yaml creates wrong data

[#2479](https://github.com/apache/camel-k/issues/2479)

Kamel uninstall should delete kamelets

[#2446](https://github.com/apache/camel-k/issues/2446)

propagate labels to deployments and pods

[#2396](https://github.com/apache/camel-k/issues/2396)

Kamelets: configuration does not seem to cascade to the integration

[#2326](https://github.com/apache/camel-k/issues/2326)

Supporting Apache Camel 3.10

[#2157](https://github.com/apache/camel-k/issues/2157)

\`extensions/v1beta1\` Ingress is deprecated

[#2139](https://github.com/apache/camel-k/issues/2139)

Wiretap to Kamelet does not work in YAML

## Keys

You can verify your download by following these [procedures](http://www.apache.org/info/verification.html) and using these [KEYS](https://www.apache.org/dist/camel/KEYS).