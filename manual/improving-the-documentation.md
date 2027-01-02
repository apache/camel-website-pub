# Improving the documentation

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Apache Camel project loves your help with the documentation: a typo fix, a better example, more details on a component, or a new page. This page tells you where the documentation lives, the conventions it follows, and how to check your change before you open a pull request.

> **Note**
> This page covers the documentation part of the website, which is written in [AsciiDoc](https://asciidoc.org/) and built with the [Antora](https://antora.org) static site generator. The other pages of the website (blog, news, download, community) are written in Markdown and built with Hugo in the [camel-website](https://github.com/apache/camel-website) repository.

## Simple changes

To fix a typo or reword a sentence, you only need a browser and a GitHub account:

1.  Click **Edit this Page** at the top of the page. It opens the source of the page on GitHub.
    
2.  Make your change, and look at it in the **Preview** tab.
    
3.  Click **Commit changes**, describe what you changed and why, and propose the change.
    
4.  Create the pull request that GitHub then offers.
    

This does not work for a page that is copied or generated: such a page starts with a comment that says so.

For anything bigger, such as changing xrefs, adding, removing or renaming pages, or reorganizing content, follow the rest of this page.

## Where the documentation lives

The pages are `.adoc` files in the Camel repositories. Most pages you edit directly. The documentation of components is partly generated from the code: the tables of options and headers come from the annotations of the component, so to change them you change the code.

 
| Content | Where to edit it |
| --- | --- |
| Camel components, data formats, languages | The `src/main/docs` folder of the module. They are symlinked under `docs/components`. |
| EIPs | `core/camel-core-engine/src/main/docs` |
| Core languages | `core/camel-core-languages/src/main/docs` (many other languages are under `components`) |
| User manual | `docs/user-manual` |
| Camel Spring Boot | Most of it is generated and appended to the component page it applies to. Editable pages are under `docs/spring-boot`, `core/camel-spring-boot/src/main/docs` and `core/camel-spring-boot-xml/src/main/docs` of `camel-spring-boot`. |
| Camel Karaf, Camel K, Camel Quarkus, Camel Quarkus examples | The `docs` folder of the repository. In `camel-quarkus`, the pages under `docs/modules/ROOT/pages/reference/components` and `docs/modules/ROOT/pages/reference/extensions` are generated, including optional snippets from, for example, `extensions/activemq/src/main/doc`. |
| Camel Kafka Connector | Editable pages are under `docs`. Most pages are generated from the JSON files of each connector under `connectors/<connector-name>/src/generated/resources`. |
| Camel Kamelets | Only `docs/modules/ROOT/pages/index.adoc` is editable. All other pages are generated from the Kamelet YAML files. |
> **Tip**
> The IntelliJ AsciiDoc plugin (it also works in the free IntelliJ IDEA Community Edition) has a preview that understands some of the Antora structure. The only reliable preview, though, is a build of the website.

## Documentation conventions

Follow these rules so that the links work on the website and the build stays green:

 
| Topic | Rule |
| --- | --- |
| Links | Use `xref:` for every link to another documentation page, never a `https://camel.apache.org/...` URL. Links to the non-documentation pages of the website, such as `link:/community/mailing-list/[mailing list]`, may stay as `link:`. |
| Links to component pages | An xref with the `components::` component name resolves to the **latest released** version on the website. The website publishes the component documentation of `main` and of the LTS branches only, so latest is the newest LTS release. For a page that exists only on `main`, such as a new component, add the version: `xref:next@components::foo-component.adoc[]`. Only link to a section anchor that exists in the version you link to. |
| Anchors | Do not add an explicit before a heading. It replaces the generated id (such as `_my_heading`) that other xrefs expect, and breaks the link checker of the website. Only add one when an id must survive a heading rename. |
| Renamed pages | Add `:page-aliases: old-name.adoc` to the header of the renamed page. Antora then writes a redirect from the old URL, and xrefs to the old name keep working. |
| Component pages | After editing a `src/main/docs/*.adoc` of a component, build `catalog/camel-catalog` and commit the copy of the page under `catalog/camel-catalog/src/generated/resources/org/apache/camel/catalog/docs/`, even for a small edit. |
| Examples in several DSLs | 
Use tabs, one tab per DSL:

```text
[tabs]
====
Java::
+
[source,java]
-----
from("timer:tick").to("log:tick");
-----

YAML::
+
[source,yaml]
-----
- route:
    from:
      uri: timer:tick
      steps:
        - to:
            uri: log:tick
-----
====
```







 |
| Section summaries | A section of a doc page can have a one-line summary of what it holds, on the line above its heading, with the hash of the text it was written for:

```text
[summary="TLS for smtps, pop3s and imaps: JavaMail properties, or sslContextParameters",summary-hash=170a29e6]
=== SSL support
```

The website renders nothing for it, and the generated id of the section stays the same. The `camel_catalog_doc` tool of the Camel CLI and its MCP server gives the summaries to an AI agent next to the section titles, so it can tell which section to read: a title such as _Usage_ or _Examples_ says little. When you change the text of a section that has a summary, update the summary if it no longer fits; the hash then marks it as stale for the report `mvn camel-package:doc-summary-report -N` (in `components`), which counts the sections with no summary or a stale one and writes them to a file with `-Dcamel.docSummary.output=sections.json`. The report never fails the build.

A summary is an attribute value: it cannot hold a double quote, and a word in braces such as `{body}` is an attribute reference that Asciidoctor tries to replace (the docs build then fails on a missing attribute), so write `${header.foo}` or `${file:name}`, which are no attribute names, or say it in words.

 |
| Diagrams | The website does not render Mermaid or other diagram languages. Draw a diagram as an SVG file and put it in the `images` folder of the module, for example `docs/user-manual/modules/ROOT/images/`, then use `image::my-diagram.svg[...]` with a text that describes it. An image of a component page goes in `src/main/docs` of the component; the build links it into `docs/components/modules/ROOT/images`. |

## Checking your change

 
| Check | What it does |
| --- | --- |
| `mvn generate-resources` in the `docs` folder | Regenerates the symlinks and the navigation of the component pages, and checks the xrefs and navs against your local checkout. It does not know the released versions, so it does not catch an xref to a page that exists only on `main`. |
| `python3 docs/tools/check_links.py` | Finds the duplicate ids and the links to missing sections that stop the build of the website. It takes a few seconds, and is the first step of the **PR doc validation** workflow. |
| `./local-build.sh quick` in the `docs` folder | Builds the documentation of your checkout into the website. The **PR doc validation** workflow also runs this on each pull request. See [below](#_local_build_instructions). |
> **Warning**
> The website build fails on any Antora warning, such as an unresolved xref or a missing image.

## Building the website locally

You need [Node.js](https://nodejs.org/) and [yarn](https://yarnpkg.com/), in the versions that the [camel-website README](https://github.com/apache/camel-website#readme) asks for.

> **Note**
> Not all Camel subprojects have a `docs/local-build.sh` yet. If yours has none, ask on the [Zulip chat](https://camel.zulipchat.com).

### Directory layout and initial setup

Check out `camel-website` next to the Camel repositories you work on, in the same parent folder:

```console
cd ~/work           # the folder that holds your camel checkout
git clone https://github.com/apache/camel-website.git
cd camel-website && yarn install
```

### Quick partial build

In the `docs` folder of your project, run:

```bash
./local-build.sh quick
```

This builds your local project into the main Camel website build. It checks the syntax of your pages, and the xrefs within your project and from it to the rest of the site. It does not check xrefs into your project.

Under `camel-website/documentation` you find only the pages of your project. In a browser, the links within your project stay in the local pages, and the links to the rest of the site go to the published website. There is no easy way to get back to your local pages.

### Full local Antora build

You only need to do this once, and again when the website changes a lot. In the `docs` folder of your project, run:

```bash
./local-build.sh full
```

This builds the entire site, with the changes of your branch, and writes a site manifest that lists all the contents of the website, so that later builds can build only a part of the site. The full build also checks that all xrefs into your project are valid.

### Partial continuous builds

After a full build, you can work on the documentation with live updates in your browser:

```bash
./local-build.sh
```

This builds the current branch of your project into the full site, starts a web server, and rebuilds the pages when you change them, with browser-sync on the pages you look at. Depending on how much content Antora generates, a rebuild may take a minute or so.

The partial build detects broken xrefs within your branch and from your branch to the rest of the site, but not broken xrefs from the rest of the site into your branch. If you rename or remove a page, do a full build or check the PR build carefully.

### Viewing a full build in httpd

After a full build (`yarn build-all` or `yarn build` in `camel-website`, not `yarn build:antora` or `local-build.sh`), and with Docker available, run `local-httpd-in-docker.sh` in `camel-website` to serve the site with httpd. This is the way to check the redirects of `page-aliases`.

## Creating a documentation pull request

1.  Fork and clone the repository, and switch to the branch you work on, usually `main`.
    
2.  Create a branch for your work, for example `git switch -c main-doc-fix`.
    
3.  Edit the `.adoc` files.
    
4.  Check your change with a [local website build](#_local_build_instructions).
    
5.  Commit, push, and open a pull request in the repository. The **PR doc validation** workflow builds the documentation of your pull request.
    

For a change that affects other parts of the site, you can also get a preview of the whole website on Netlify:

1.  Fork and clone the `camel-website` repository, and create a branch, for example `git switch -c camel-main-456`. This works for any number of documentation pull requests against any number of repositories.
    
2.  Find the `url` of each repository you changed under `content.sources` in `antora-playbook-snippets/antora-playbook.yml`, and the branches you changed under that `url`.
    
3.  Add something like this to the end of `antora-playbook-snippets/antora-playbook.yml`:
    
    ```yaml
        - require: '@djencks/antora-source-map'
    #      log_level: trace (1)
          source_map: (2)
            - url: 'https://github.com/apache/camel-kamelets.git' (3)
              mapped_url: 'https://github.com/myname/camel-kamelets.git' (4)
              branches: (5)
                - branch: main (6)
                  mapped_branch: main-doc-fix (7)
    ```
    
    <table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>Trace logging shows in detail what changed from the regular playbook. This helps when the build does not do what you expect.</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>The list of source URLs to substitute, usually only one.</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td>The GitHub URL of the repository you work on.</td></tr><tr><td><i class="conum" data-value="4"></i><b>4</b></td><td>The GitHub URL of your fork.</td></tr><tr><td><i class="conum" data-value="5"></i><b>5</b></td><td>The list of changed branches, usually only one.</td></tr><tr><td><i class="conum" data-value="6"></i><b>6</b></td><td>The branch your pull request merges into.</td></tr><tr><td><i class="conum" data-value="7"></i><b>7</b></td><td>The branch of your pull request.</td></tr></tbody></table>
    
4.  Test the playbook locally with `yarn build:antora` or `yarn build`.
    
5.  Commit the playbook change, push it to your fork of `camel-website`, and open a pull request.
    
6.  The pull request page shows the link to the Netlify preview. Check the build for problems and look at the preview.
    
7.  When your content pull request is approved and merged, close the `camel-website` pull request: it is not merged.
    

## New, renamed, or removed pages

-   Add, rename or remove the xref of the page in the `nav.adoc` of the module.
    
-   The menu of the components, data formats and languages is generated from the pages. To add a page about one part of a component, name it after the component page: `kafka-security.adoc`, next to `kafka-component.adoc`, is below Kafka in the menu. With the title `Kafka - Security`, the menu shows it as _Security_. Build the `docs` module to update the menu.
    
-   For a renamed page, add `:page-aliases:` with the old name (see [Documentation conventions](#_documentation_conventions)).
    
-   Build the entire website and check the Antora log for broken xrefs.
    

When you change xrefs, read [A guide to xrefs](#_a_guide_to_xrefs) first, and build the entire website.

## Adding a new component version

See [Updating the website after a release](release-guide-website.md).

## A guide to xrefs

For the general xref syntax, see [the Antora documentation](https://docs.antora.org/antora/latest/page/xref/). The structure of the Camel documentation allows only a few forms of xrefs.

> **Important**
> Do not confuse Antora components with Camel components. An Antora component corresponds more or less to a Camel subproject, never to a Camel component. All the Camel components are documented in one Antora component named `components`. In this section, "component" means an Antora component.

An Antora component can be **distributed**: its content comes from more than one place, possibly from several repositories. For instance, the `components` component has content from the main Camel repository, under the start paths `docs/components` and `core/camel-core-engine/src/main/docs`, and from the `camel-spring-boot` repository, under `components-starter` and `docs/components`. The content may also be collected from a Maven-friendly layout by an Antora extension, instead of the normal Antora structure.

### Xrefs within an Antora component

There is never a reason to link from one version of a component to another version. Leave out the version and the component segments of the xref, so the link stays in the current version. For example, in the `components` component:

```text
xref{blank}:eips:enterprise-integration-patterns.adoc[]
```

and **not**:

```text
xref{blank}:next@components:eips:enterprise-integration-patterns.adoc[]
```

Do this no matter how many locations the component is distributed over. An xref within the same module can leave out the module segment, although it does no harm.

Do not add the component name either: the link then goes to the `latest` version (the newest version that is not a prerelease, so not `next`), not to the current version.

### Links to the user manual

The user manual (`manual`) is [unversioned](https://docs.antora.org/antora/latest/component-with-no-version/): leave out the version segment. For example, this links to this page from anywhere in the documentation:

```text
xref:manual::improving-the-documentation.adoc[]
```

### Links from the user manual to component pages

The user manual is built from `main`, but `xref:components::...` links to the latest released version of the component pages. A page that is new on `main` is not there yet, so link to it with `next@`:

```text
xref{blank}:next@components:others:test-dst.adoc[]
```

Change such links to the plain form once the page is in a released version that the website publishes.

### Links between subprojects

Each version of a Camel subproject goes with specific versions of the other subprojects. These versions are set in the `antora.yml` component descriptor of the documentation of the subproject. For a distributed component, each start path has a component descriptor, but only one has the additional `asciidoc/attributes` key. For example:

```yaml
name: camel-kafka-connector
title: Camel Kafka Connector
version: next
prerelease: true
display-version: Next (Pre-release)

nav:
- modules/ROOT/nav.adoc

asciidoc:
  attributes:
    camel-version: 3.12.x
    camel-k-version:
    camel-kamelets-version: 0.3.0
```

Use these attributes to link to the documentation of the related subproject, for example:

```text
xref{blank}:{camel-version}@components:eips:enterprise-integration-patterns.adoc[]
```

If an attribute is missing, raise an issue rather than using a concrete version.