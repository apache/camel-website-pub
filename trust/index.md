# Why teams trust Apache Camel

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Apache Camel has been running in production since 2007. Some of the largest organizations in the world (banks, airlines, hospitals, government agencies, and Fortune 10 companies) route business-critical traffic through Camel every second of every day.

That kind of reliance has to be earned, and it cannot be claimed with a logo or a badge. We earn it the same way on every release: in the open, on a predictable schedule, with security handled transparently, and as a community that answers to no single vendor. Everything below is a matter of public record: you do not have to take our word for any of it. That is what we mean by _trust by default_, and it is the reason to choose Apache Camel.

## A predictable release cadence

Camel ships a new release almost every month, so fixes and improvements reach you in weeks rather than years. Designated **Long Term Support (LTS)** releases receive bug and security fixes for up to a year, giving you a stable target you can plan around. We treat backward compatibility as a feature: the rare breaking change is always documented in the [Migration and Upgrade](../manual/migration-and-upgrade.md) guide, so an upgrade never holds a surprise. The data backs this up: [280+ releases over 19 years with zero gaps](../blog/2026/06/camel-always-on/index.md) and a core API so stable that [code from the first commit in 2007 still compiles unchanged](../blog/2026/06/camel-dna-19-years/index.md).

[See the releases](../download/index.md)

## Security handled in the open

Every reported vulnerability is handled through the Apache Software Foundation’s coordinated disclosure process and published as a full, PGP-signed advisory, an unbroken public track record that goes back to 2013. A canonical [Security Model](../manual/security-model.md) documents exactly where the trust boundaries sit and what is in or out of scope, fixes go to the supported LTS lines as well, and we proactively review and harden the framework rather than wait for someone else to find the problem.

[Security & advisories](../security/index.md)

## A busy advisory page is a good sign

In 2026 we published [**167 security advisories**](../security/index.md), and 3 the year before. Camel did not become less secure in a year: AI tools made it possible to search all of the code for weaknesses, and we and others did. The largest batch was 52 advisories on 2 December 2026, the day Camel 4.24.0 was released with the fixes. That is what an active security effort looks like from the outside, not a framework springing leaks. Researchers across the industry report their findings to the ASF’s private security list, and we go looking ourselves: when one component turns out to mishandle inbound message headers, we sweep the connector portfolio for the same pattern instead of patching only the one that was reported. That is why advisories arrive in families, and why every reporter is credited by name in the advisory that follows.

Each one costs work you never see: triage against the [Security Model](../manual/security-model.md), a fix with regression tests, a CVE assignment, and a written, signed advisory carrying the affected version ranges and a workaround you can apply today — and then the backport. The fixes go to the supported LTS lines as well: a fix in a component that many use, such as Kafka, goes to every supported branch. In rare cases, **6 of the 167**, a fix did not go to every LTS line it affects, and the advisory says which release has it. We decide that case by case: how risky the change is for a maintenance release, and how commonly the component is used.

None of it becomes public until the fixes have shipped, and we publish even when a hardening change has no known exploit path — because the alternative is asking you to trust a silence you cannot check. Read [the October 2026 advisories](../blog/2026/10/camel-security-advisories-4.23.0/index.md) for how one batch of 38 was handled, and [Built to Patch Fast](../blog/2026/07/camel-security-advisories-4.21.0/index.md) for the full timeline and the process behind the July 2026 one — including two fixes that turned out to be incomplete and a vulnerability we introduced ourselves.

[See every advisory](../security/index.md)

## A vendor-neutral community

Camel is an Apache Software Foundation project, governed by a meritocratic community under the ASF’s open and vendor-neutral model. No single company controls its roadmap, and no one can take it away from you. Development happens entirely in the open on public mailing lists and chat, and anyone is free to read the code, propose a change, review a release, or verify a fix for themselves. The numbers tell the story: [1,600+ contributors from 450+ companies across 20+ countries](../blog/2026/06/camel-by-the-numbers/index.md). And behind those contributors, the [same core engineering team](../blog/2026/07/camel-who-maintains/index.md) has maintained Camel since 2009 — through multiple acquisitions — contributing 78–96% of all commits every single year. When you hit a bug in a component written ten years ago, the person who wrote it is likely still an active committer.

[Meet the community](../community/)

## Proven in production

More than 100 known organizations run Apache Camel in production: UPS processing tens of billions of messages a day, CERN, SAP’s Integration Suite, alongside banks, airlines, healthcare providers, and national governments across six continents. Commercial platforms from Red Hat, SAP, and others are built directly on Camel. Companies don’t contribute patches to software they evaluate — [450+ corporate email domains in the git history](../blog/2026/06/camel-by-the-numbers/index.md) prove production usage no case study can match. One of those stories in detail: [Echonect](../blog/2026/07/echonect-fifteen-years-apache-camel/index.md), one of Europe’s larger SMS gateways, has run on Camel for fifteen years — 500+ messages per second per node, 99.97% uptime, same team, same architecture.

[Who uses Camel](../community/user-stories/index.md)

## Built to last, not to rewrite

Some frameworks reinvent themselves every few years — new APIs, new concepts, painful migrations. Camel does not. The `from().to()` pattern from the [very first commit in 2007](../blog/2026/06/camel-dna-19-years/index.md) still compiles and runs unchanged today. Four major versions, five technology eras (ESBs, SOA, microservices, cloud-native, AI), and the core DNA has stayed stable. You learn Camel once. Your routes, your patterns, and your team’s expertise carry forward — they do not expire with the next major release.

[Read the story](../blog/2026/06/camel-dna-19-years/index.md)

## A proven bug fix track record

Reported bugs are fixed within a few days: the median is about **1 day**, over the 8,379 bugs fixed since 2007, and three out of four are fixed within a week.

In 2026 we searched for bugs ourselves, with AI-assisted scans. 2,938 bugs were reported, about nine times as many as in 2025, and the median was still between one and two days. We do not fix every bug we find ourselves at once: some stay open while we work on something more important, and before a release we go through the open ones, so that as many as possible are fixed in it. The numbers for every year up to June 2026 are in the blog post.

[See the data](../blog/2026/06/camel-bug-fix-track-record/index.md)

## Every change tested, on every supported branch

Every pull request and every commit to `main` and the LTS branches is built and tested on GitHub Actions and the ASF Jenkins, across multiple JDK versions and on x86\_64, ppc64le, and s390x. The load keeps growing: in 2026 more than 10,000 pull requests were merged on `main`, three times as many as in 2025, and more than 1,200 on the LTS branches. So we [invested in the CI](../blog/2026/11/camel-core-ci-improvements/index.md). A year ago, the full Jenkins test matrix came up green only one to four times a year. Today it is green several times a day, and a full build of `main` takes **1h24 instead of 5h45**. Flaky tests are tracked in Develocity and fixed rather than tolerated, and a small pull request gets its feedback in 20 minutes instead of 35. Fast, reliable feedback is what lets a security fix be reviewed, merged, and backported to every LTS line within days.

[How we did it](../blog/2026/11/camel-core-ci-improvements/index.md)

## Hunting the bugs that are hard to reproduce

Some bugs only show up once in a few hundred runs: a connection that drops while a commit is in flight, or a lock that expires during a slow poll. A code review does not find them reliably, and an ordinary test does not hit them, because a test cannot choose the order in which things happen. So we go after them on purpose. [Deterministic simulation tests](../components/next/others/test-dst.md) run the real code of a consumer on a seeded, virtual clock, against a fake of the external system that injects faults: thousands of runs take seconds, and a failing run replays exactly. For Camel 4.24 they found consumers for MongoDB, AWS Kinesis and Azure Service Bus that skipped or redelivered messages in 2 to 3% of the runs, each then reproduced in a plain unit test and fixed. We also ran the most used components (SQL, JDBC, JPA, Kafka, JMS, RabbitMQ, HTTP, FTP, SFTP and MongoDB) against real servers behind a network fault proxy that resets connections, freezes the backend or drops every packet, and fixed what hung or left work half done. AI-assisted scans, which read each component next to its documentation and its tests, account for many of the **1,233 bug fixes in Camel 4.24**, each with a test. The point is to find these edge cases ourselves, before they find you in production. And you can do the same to your own routes: [chaos testing](../components/next/others/chaos.md) turns on faults while you develop, and shows whether your error handling copes.

[How we found them](../blog/2026/12/camel424-whatsnew/index.md#finding-the-rare-bugs)

## 500+ dependencies kept current

Camel manages over 500 third-party dependencies. Across 20 minor releases, the community made [**2,449 dependency version updates**](../blog/2026/06/camel-dependency-updates/index.md) — an average of 122 per release. This quiet, invisible work keeps the framework secure and compatible, so you are not stuck waiting for a critical library upgrade.

[See the numbers](../blog/2026/06/camel-dependency-updates/index.md)

## SBOMs ship with every release

Every Camel release since 4.0.3 ships with PGP-signed CycloneDX SBOMs (JSON and XML), giving you a machine-readable inventory of every dependency in the framework. Need an SBOM for your own application? The Camel CLI can generate one with a single command (`camel sbom`), and Maven-based projects (Spring Boot or Quarkus) can add the standard CycloneDX plugin. Whether it is the EU Cyber Resilience Act or US Executive Order 14028, the [SBOM box is already checked](../blog/2026/06/camel-sbom-supply-chain/index.md).

[How to generate SBOMs](../manual/sbom.md)

## Secure out of the box

Apache Camel doesn’t just fix vulnerabilities after they are found — it also looks for insecure configuration before it reaches production. Every option in the Camel component catalog carries machine-readable security metadata that identifies whether it is security-sensitive and whether enabling it introduces a known risk. At startup, Camel uses this metadata to validate configuration before a single message is processed.

Camel validates security-sensitive configuration at startup, covering secrets, transport security, serialization, and production-only settings. Components are designed with secure defaults so that the safest configuration is also the easiest one to use.

In **production mode** (`camel.main.profile = prod`), the default is `fail`: the application does not start when the check finds an insecure setting, unless you allow that setting. Without the profile, you get a warning in the log, so existing applications are not broken.

It is a check of the configuration at startup, not a sandbox at runtime. It does not look at the options in the endpoint URIs of your routes, or at the messages.

[Security Policy Enforcement](../manual/security-policy.md)

## Measured with AI, not only claimed

AI coding assistants know Camel well: it has been open source [for 19 years](../blog/2026/06/camel-ai-trained/index.md), with a stable API and more than 11,600 questions on Stack Overflow. But what a model learned gets old, and it does not know the newest release. So Camel gives the assistant what it needs while it works: the documentation in Markdown, a catalog of every option, a schema for YAML routes, and a [CLI](../manual/camel-jbang.md) that checks and runs a route in seconds.

We measure if that works. Given the Camel CLI as tools, a frontier model [built all 13 beginner examples](../blog/2026/09/camel-local-model-benchmark/index.md) from a one-line description each. Since then we run the harder examples with a local model on a 64 GB Mac mini. In December 2026 a new model [started at 74%, and reached 93%](../blog/2026/12/camel-local-model-benchmark-round-5/index.md) after one week of fixes in Camel. Many of the things that stop a model are wrong for people too, so the fixes help everybody. It works in the other direction as well: for the 4.22 LTS release, we [pointed a frontier AI model at the codebase](../blog/2026/07/camel-not-afraid-of-ai/index.md) and fixed 165 bugs it found — concurrency races, silent data loss, and security gaps that are hard for humans to spot.

[Camel and AI](../ai/index.md)

Trust is not a feeling. It is a record. Camel’s is public and unbroken: every release, every advisory, and every line of code is out in the open for you to check.

**Read next:** [Camel and AI](../ai/index.md), building routes with AI, and routes as tools for AI agents. Part of [Why Camel](../why-camel/index.md).