# Apache camel-k 1.2.1 Release

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

## New and Noteworthy

## Supported Java version

This version supports Java 11.

## Apache Camel K

| Download | Signature and checksum |
| --- | --- |
| [camel-k-client-1.2.1-linux-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-linux-amd64.tar.gz) (Linux AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-linux-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-linux-amd64.tar.gz.sha512) |
| [camel-k-client-1.2.1-linux-arm64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-linux-arm64.tar.gz) (Linux ARM64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-linux-arm64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-linux-arm64.tar.gz.sha512) |
| [camel-k-client-1.2.1-darwin-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-darwin-amd64.tar.gz) (Darwin AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-darwin-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-darwin-amd64.tar.gz.sha512) |
| [camel-k-client-1.2.1-darwin-arm64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-darwin-arm64.tar.gz) (Darwin ARM64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-darwin-arm64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-darwin-arm64.tar.gz.sha512) |
| [camel-k-client-1.2.1-windows-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-windows-amd64.tar.gz) (Windows AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-windows-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-client-1.2.1-windows-amd64.tar.gz.sha512) |
| [camel-k-sources-1.2.1.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-sources-1.2.1.tar.gz) (Sources) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-sources-1.2.1.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.2.1/camel-k-sources-1.2.1.tar.gz.sha512) |

## Git tag checkout

Release is tagged with `v1.2.1` in the Git, to fetch it use:

```
git clone https://github.com/apache/camel-k.git
cd camel-k
git checkout v1.2.1
```

## Resolved issues

Here is a list of all the issues that have been resolved for this release

[#1786](https://github.com/apache/camel-k/pull/1786)

Fix #1785: propagate klb changes to integrations

[#1785](https://github.com/apache/camel-k/issues/1785)

Changes to KameletBinding must be propagated to Integrations

[#1778](https://github.com/apache/camel-k/issues/1778)

KameletBinding to broker fails

[#1774](https://github.com/apache/camel-k/issues/1774)

Kamelet binding to an explicit URI failing

## Keys

You can verify your download by following these [procedures](http://www.apache.org/info/verification.html) and using these [KEYS](https://www.apache.org/dist/camel/KEYS).