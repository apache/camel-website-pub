# Updating the website after a release

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

After a release, the website gets the documentation of the new version. This takes two changes:

1.  In the content repositories: the new release branch declares its own documentation version instead of `next`.
    
2.  In `camel-website`: the Antora playbook lists the new branch.
    

Most steps are the same for all releases, although some details vary. There are several cases:

-   A single repository release, such as `camel-kafka-connector`.
    
-   A set of separately versioned repositories, such as `camel-k` and `camel-kamelets`.
    
-   The main `camel` and `camel-spring-boot` repositories, which are versioned together.
    

You can change the content repositories as part of the release preparation, or later. You can open the pull request for the `camel-website` playbook at any time, but merge it only after the release vote has passed.

> **Note**
> The website publishes the component documentation of `camel` and `camel-spring-boot` for `main` and for the LTS branches only (for example `camel-4.22.x` and `camel-4.18.x`). The user manual is built from `main` only.

This page uses the notation `<repo short name>:<path>` for the file to change. For instance, `camel:docs/components/antora.yml` is the `docs/components/antora.yml` component descriptor in the main Camel repository, in the branch under discussion.

## After the new release, branches are created in all affected content repositories

These are always branches from `main`. All the new branches, such as `camel-4.22.x`, need changes. The changes are almost the same whether the new branch is LTS or not.

### Changes to the new branches (such as `camel-4.22.x`) in the content repositories

1.  Look at the `content.sources` key of `camel-website:antora-playbook-snippets/antora-playbook.yml` and find the URLs of the repositories.
    
2.  For each URL, find the `start_path` or `start_paths` key.
    
3.  For each start path, find the `antora.yml` component descriptor at that path in the new branch of the repository. For each Antora component, exactly one of its component descriptors has more information than the name and the version. Update the version in all its component descriptors, and the additional information only in the one that has it. The primary component descriptor, copied from `main`, has the version `next` and related properties, and looks something like this:
    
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
        camel-kamelets-version: 0.3.0
        prerelease: true
    ```
    
4.  Set the version to the documentation version of the new release, for example `0.11.0`.
    
5.  Remove the top-level `prerelease` key.
    
6.  If the new release is LTS, set `display-version`, for example to `0.11.0 (LTS)`. Otherwise, remove the `display-version` key.
    
7.  Check the versions in `asciidoc/attributes`. They are the other Camel subprojects this one depends on.
    
    -   For subprojects outside the current release set, they do not change.
        
    -   For subprojects in the same release set, such as `camel` and `camel-spring-boot`, update them to the new version of the other subproject.
        
    
8.  Remove `prerelease` from `asciidoc/attributes`.
    
9.  If the release is LTS, add an `lts` attribute with the end-of-service date.
    
10.  Find the `source-map.yml` file next to the `antora.yml` component descriptor. It looks something like this:
     
     ```yaml
         - require: '@djencks/antora-source-map'
     #      log_level: trace
           source_map:
             - url: 'https://github.com/apache/camel-kamelets.git'
               mapped_url: './../camel-kamelets'
               branches:
                 - branch: main
                   mapped_branch: HEAD
     ```
     
     Change `- branch: main` to the branch of the release, for example `- branch: 0.6.x`.
     
11.  Build each project (for example `mvn clean install -Dquickly`) and check for generated changes to commit (or to undo if there are tooling problems).
     
12.  The `docs` folder of the subproject also has `local-build.sh`, `source-map.yml` and `source-watch.yml` files. They support [local partial builds of the subproject](improving-the-documentation.md#_local_build_instructions). In `source-map.yml`, change the `branch` value from `main` to the name of the new Git branch.
     

As the playbook does not list the branches with these changes yet, you can keep them on a pull request branch, or merge them into the release branch.

> **Note**
> For example, for the `camel-4.22.x` LTS branch, `camel:docs/components/antora.yml` changed from:
>
> ```yaml
> version: next
> prerelease: true
> display-version: Next (Pre-release)
> ```
>
> to:
>
> ```yaml
> version: 4.22.x
> display-version: 4.22.x (LTS)
> ```
>
> and `camel:core/camel-core-engine/src/main/docs/antora.yml`, the other descriptor of the `components` component, got `version: 4.22.x`.

### Playbook changes

These changes go through a pull request. Build the website locally to check for problems.

1.  As in the previous section, find the URLs of the repositories under the `content.sources` key of `camel-website:antora-playbook-snippets/antora-playbook.yml`.
    
2.  Under `branches`, add the new branch right below `main`, so that the branches are listed newest first. This is the Git branch name, which is related to, but usually not the same as, the Antora component version.
    
3.  Build the website, following the [local build instructions](improving-the-documentation.md#_local_build_instructions).
    
4.  Open the pull request, following the [instructions for a documentation pull request](improving-the-documentation.md#_creating_a_documentation_pull_request). Unlike a preview pull request, this `camel-website` pull request is merged: remove the `source-map` extension configuration that you used for the preview first.
    

### Notes for specific projects

#### camel-quarkus

The Maven build sets many of the versions in the `antora.yml` component descriptor from `pom.xml` properties. Check their values after the build. If the build sets wrong values, fix or disable the Groovy script that sets them.

## Removing obsolete component versions

After a release, you may be able to remove old documentation versions of subprojects. This depends on whether current versions of other subprojects still depend on the old versions.

The practical approach: remove the old branches from the playbook and build the site. If broken xrefs point to a removed version, put it back.

You can also look at the component descriptors of the older versions of the subprojects that depend on the current subproject, but there is no easy way to find them without looking at all of them.