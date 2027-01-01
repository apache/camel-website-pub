# Apache camel-k 1.10.1 Release

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

## New and Noteworthy

## Supported Java version

This version supports Java 11.

## Apache Camel K

| Download | Signature and checksum |
| --- | --- |
| [camel-k-client-1.10.1-linux-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-linux-amd64.tar.gz) (Linux AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-linux-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-linux-amd64.tar.gz.sha512) |
| [camel-k-client-1.10.1-linux-arm64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-linux-arm64.tar.gz) (Linux ARM64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-linux-arm64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-linux-arm64.tar.gz.sha512) |
| [camel-k-client-1.10.1-darwin-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-darwin-amd64.tar.gz) (Darwin AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-darwin-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-darwin-amd64.tar.gz.sha512) |
| [camel-k-client-1.10.1-darwin-arm64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-darwin-arm64.tar.gz) (Darwin ARM64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-darwin-arm64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-darwin-arm64.tar.gz.sha512) |
| [camel-k-client-1.10.1-windows-amd64.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-windows-amd64.tar.gz) (Windows AMD64 CLI) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-windows-amd64.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-client-1.10.1-windows-amd64.tar.gz.sha512) |
| [camel-k-sources-1.10.1.tar.gz](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-sources-1.10.1.tar.gz) (Sources) | [PGP Signature](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-sources-1.10.1.tar.gz.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-k/1.10.1/camel-k-sources-1.10.1.tar.gz.sha512) |

## Git tag checkout

Release is tagged with `v1.10.1` in the Git, to fetch it use:

```
git clone https://github.com/apache/camel-k.git
cd camel-k
git checkout v1.10.1
```

## Resolved issues

Here is a list of all the issues that have been resolved for this release

[#3710](https://github.com/apache/camel-k/pull/3710)

Align to Camel-k-runtime 1.15.0 and camel-kamelets 0.9.1 tag

[#3709](https://github.com/apache/camel-k/pull/3709)

\[Backport\] feat(cli): promote allow Integration update

[#3707](https://github.com/apache/camel-k/pull/3707)

Added Support for Azure Key Vault addon

[#3704](https://github.com/apache/camel-k/pull/3704)

GCP Vault Support on 1.10.x

[#3692](https://github.com/apache/camel-k/pull/3692)

\[BACKPORT-1.10.x\] fix(#3671): Fix native mode for KameletBinding

[#3690](https://github.com/apache/camel-k/pull/3690)

More docs about AWS Secret Manager Vault on 1.10.x

[#3685](https://github.com/apache/camel-k/pull/3685)

Backport aws sec manager vault 1.10.x

[#3657](https://github.com/apache/camel-k/issues/3657)

OLM installtion needs to set KAMEL\_OPERATOR\_ID EnvVar

[#3619](https://github.com/apache/camel-k/issues/3619)

1.10.x Smoke test failure TestBindingWithImage

[#3605](https://github.com/apache/camel-k/issues/3605)

Release 1.10.1

## Keys

You can verify your download by following these [procedures](http://www.apache.org/info/verification.html) and using these [KEYS](https://www.apache.org/dist/camel/KEYS).