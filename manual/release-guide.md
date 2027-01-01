# Release Guide

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

This guide is for the release manager: it covers how to create and publish a release of Camel and of Camel Spring Boot. To add the documentation of the new version to the website, see [Updating the website after a release](release-guide-website.md).

![The release flow: build and stage the release (catalog sync, license check, dry run, release:prepare and release:perform, the WinGet ZIP in dist/dev, close the Nexus staging repository, the same for Camel Spring Boot), vote on the dev list, and after the vote passes publish it (release the Nexus repository and the JIRA version, copy the distribution, SBOMs and schemas, merge the release branch, publish the camel-cli packages)](_images/release-flow.svg)

The release has these phases:

 
| Phase | Steps |
| --- | --- |
| Once per release manager | [Prerequisites](#ReleaseGuide-Prequisites), [GPG setup](#ReleaseGuide-GPG), [Maven setup](#ReleaseGuide-MavenSetup) |
| Build and stage | [Creating the release](#ReleaseGuide-CreatingTheRelease-Camel), then [the same for camel-spring-boot](#ReleaseGuide-CreatingTheRelease-Camel-spring-boot) |
| After the vote passes | [Publishing the release](#ReleaseGuide-PublishingTheRelease-Camel), [publishing the camel-cli packages](#ReleaseGuide-PublishingCamelCli), [publishing the schemas](#Publish-xsd-schemas) |
| Optional, later | [Tagging the examples](#Tagging-examples) |
| New LTS line only | [Creating a new LTS branch](#ReleaseGuide-CreatingNewLTSBranch) |

## Prerequisites

To prepare or perform a release, you **must be** at least an Apache Camel committer.

-   The artifacts of every release must be **signed**.
    
-   Your public key must be in the `KEYS` file.
    
-   Your public key should also be cross-signed by other Apache committers (for example at a key signing party at ApacheCon).
    
-   Your `~/.m2/settings.xml` must have the Maven configuration below.
    
-   It helps to know the release settings of the parent Apache POM.
    
-   Use JDK 25 or newer. The `release` profile enforces it, so that the multi-release jars get all their layers (`java-21` and `java-25`).
    
-   The `-Prelease` Maven profile cross-compiles the native `camel-x64.exe` and `camel-arm64.exe` Windows bootstraps using the `x86_64-w64-mingw32-clang` and `aarch64-w64-mingw32-clang` compilers from [llvm-mingw 20260616](https://github.com/mstorsjo/llvm-mingw/releases/tag/20260616). For a local release, install that toolchain and add its `bin/` directory to `PATH`; a missing toolchain causes a loud build failure (never a silent skip). The CI snapshot-deploy pipeline (`Jenkinsfile.deploy`) reuses an agent-provided toolchain when it is already on `PATH` and otherwise downloads the pinned, SHA256-verified copy automatically, so no manual provisioning of the Jenkins agents is required.
    

## GPG setup

> **Note**
> This step is required, and it is the same whether you release the main Camel project or a subproject (such as camel-k or camel-quarkus).

You set up the GPG key once, typically before your first release. Check that the `gpg` binary is available with `gpg --version`.

### Create a new GPG key

```bash
gpg --full-gen-key
```

The command asks a series of questions. See the procedure on [another Apache project page](https://cwiki.apache.org/confluence/display/PEGASUS/Configure+GPG+key) for details.

Then add your key to the `KEYS` file in the root folder of the Camel repository.

> **Important**
> Always add the GPG key to the `KEYS` file of the main Camel project, even when you release a Camel subproject.

```bash
gpg --list-sigs "you@apache.org" >> KEYS && gpg --armor --export "you@apache.org" >> KEYS
```

To check that you did not break the file, make sure that an import works:

```bash
gpg --import-options show-only --verbose --import --dry-run KEYS
```

Check that the key you added is listed. Then commit the change and open a pull request with the new `KEYS` file.

### Sync GPG keys

Each time the `KEYS` file of the main project changes, copy it to the Camel dist repository, which publishes it. Use `svn` with your Apache credentials:

```bash
svn checkout https://dist.apache.org/repos/dist/release/camel camel-dist
cd camel-dist
cp /path/to/repo/camel/KEYS . # replace the path with your main project repository
svn commit -m "Add GPG key for Your Name"
```

After a few minutes, the change shows up on [https://downloads.apache.org/camel/](https://downloads.apache.org/camel/), where users get the `KEYS` file. After each change, send a short email to [dev@camel.apache.org](mailto:dev@camel.apache.org) to let everybody know.

### Promote the GPG key publicly

Copy the fingerprint of your key to your [https://id.apache.org](https://id.apache.org) account:

```bash
$ gpg --fingerprint

pub   rsa4096 2023-05-26 [SC]
      xyzz accc brrr dsad 1234  1234 1234 1234 1234 1234    <-- This is the fingerprint!
uid           [ultimate] Your Name (gpg key) <you@apache.org>
sub   rsa4096 2023-05-26 [E]
```

Then send your key to the key servers, which are used later to verify the signed artifacts:

```bash
$ gpg -k

pub   rsa4096 2023-05-26 [SC]
      1234123412341234123412341132132131312123            <-- This is the key you need!
uid           [ultimate] Your Name (gpg key) <you@apache.org>
sub   rsa4096 2023-05-26 [E]

gpg --keyserver hkp://keyserver.ubuntu.com --send-keys 1234123412341234123412341132132131312123
gpg --keyserver hkp://keys.openpgp.org --send-keys 1234123412341234123412341132132131312123
```

Now you can proceed with the release.

## Maven Setup

Before you deploy anything to the [Apache Nexus repository](https://repository.apache.org) with Maven, configure your `~/.m2/settings.xml` so that the deployed artifacts are group-writable. Otherwise, other developers cannot overwrite your SNAPSHOT releases with newer versions.

The settings follow the guidelines of the Maven project. Pay attention to the [password encryption recommendations](https://maven.apache.org/guides/mini/guide-encryption.html).

```xml
<settings>
  ...
  <servers>
    <!-- Per https://maven.apache.org/developers/committer-settings.html -->

    <!-- To publish a snapshot of some part of Maven -->
    <server>
      <id>apache.snapshots.https</id>
      <username> <!-- YOUR APACHE LDAP USERNAME --> </username>
      <password> <!-- YOUR APACHE LDAP PASSWORD --> </password>
    </server>
    <!-- To publish a website of some part of Maven -->
    <server>
      <id>apache.website</id>
      <username> <!-- YOUR APACHE LDAP USERNAME --> </username>
      <filePermissions>664</filePermissions>
      <directoryPermissions>775</directoryPermissions>
    </server>
    <!-- To stage a release of some part of Maven -->
    <server>
      <id>apache.releases.https</id>
      <username> <!-- YOUR APACHE LDAP USERNAME --> </username>
      <password> <!-- YOUR APACHE LDAP PASSWORD --> </password>
    </server>
    <!-- To stage a website of some part of Maven -->
    <server>
      <id>stagingSite</id> <!-- must match hard-coded repository identifier in site:stage-deploy -->
      <username> <!-- YOUR APACHE LDAP USERNAME --> </username>
      <filePermissions>664</filePermissions>
      <directoryPermissions>775</directoryPermissions>
    </server>

  </servers>
  ...
  <profiles>
    <profile>
      <id>release</id>
      <properties>
        <gpg.useagent>false</gpg.useagent>
        <gpg.passphrase><!-- YOUR GPG PASSPHRASE --></gpg.passphrase>
        <test>false</test>
      </properties>
    </profile>

  </profiles>
...
</settings>
```

## Creating a New LTS Branch

When you create a new LTS release branch (for example `camel-4.22.x`), take these steps in addition to creating the branch:

1.  Add branch protection in `.asf.yaml` (on the `main` branch):
    
    The `.asf.yaml` file in the `main` branch controls GitHub branch protection for the entire repository. Add the new branch to the `protected_branches` section to prevent force pushes and accidental branch deletion:
    
    ```yaml
    github:
      protected_branches:
        main: {}
        camel-4.14.x: {}
        camel-4.18.x: {}
        camel-4.22.x: {}   # <-- add new LTS branch here
    ```
    
    > **Note**
    > `.asf.yaml` does not support wildcard patterns: each branch must be listed explicitly. Only the `.asf.yaml` on the default branch (`main`) is used for repository-level settings like branch protection.
    
2.  Remove branch protection for EOL branches:
    
    When an LTS branch reaches end of life, remove it from the `protected_branches` section in `.asf.yaml`.
    

## Creating the Release

Take these steps to create a new Camel release:

1.  Get the latest source from Git, check out the branch to build from (`BRANCH_NAME`), and create a release branch from it:
    
    ```
    $ git clone https://gitbox.apache.org/repos/asf/camel.git
    $ cd camel
    $ git checkout BRANCH_NAME
    $ git checkout -b release/NEW-VERSION
    ```
    
2.  Make sure the catalog has the latest Apache Camel security advisories and known releases of camel-website, as the release ships them (the CVE audit of the Camel CLI and the Camel Maven plugins reads them). Run the [Sync catalog with camel-website](https://github.com/apache/camel/actions/workflows/sync-catalog-website.yml) workflow (**Run workflow**) and merge the PR it opens for the branch, if any, before you go on. It also runs every Monday. Or sync locally and commit the changes:
    
    ```
    $ ./mvnw -Dquickly install -pl tooling/maven/camel-package-maven-plugin -am
    $ ./mvnw -pl catalog/camel-catalog camel-package:update-security-advisories camel-package:update-camel-releases
    ```
    
    -   On an LTS branch older than 4.24, run only `camel-package:update-camel-releases`: those branches have no advisories in the catalog.
        
    
3.  Perform a license check with [Apache Rat](http://creadur.apache.org/rat/apache-rat-plugin):
    
    ```
    ./mvnw -e org.apache.rat:apache-rat-plugin:check
    grep -e ' !?????' target/rat.txt
    ```
    
    -   The second command lists all files without a valid license header. The list should be empty. Otherwise, add valid license headers and run the commands again before you go on.
        
    
4.  Do a release dry run to check for problems:
    
    ```
    ./mvnw release:prepare -DdryRun -Prelease
    ```
    
    -   The release plugin will prompt for a release version, an SCM tag and the next release version.
        
    -   Use a three-digit release version of the form `MAJOR.MINOR.PATCH`, for example `4.25.0`.
        
    -   For the tag, use `camel-MAJOR.MINOR.PATCH`, for example `camel-4.25.0`.
        
    -   For the next version, increase the patch version and append `-SNAPSHOT`, for example `4.25.1-SNAPSHOT`.
        
    -   Check the generated signature files:
        
        ```
        $ gpg --verify core/target/core-4.25.0-SNAPSHOT.pom.asc
        gpg: assuming signed data in 'core/target/core-4.25.0-SNAPSHOT.pom'
        gpg: Signature made Thu 08 Jan 2026 10:07:47 AM CET
        gpg:                using EDDSA key D5A8412A12BFEBD9C7362CD8CED552456D5000FB
        gpg: Good signature from "Your Name <you@apache.org>" [ultimate]
        ```
        
    
5.  Prepare the release:
    
    -   First clean up the dry run results:
        
        ```
        $ ./mvnw release:clean -Prelease
        ```
        
    -   Next prepare the release:
        
        ```
        $ ./mvnw release:prepare -Prelease
        ```
        
    -   This command:
        
        1.  Sets the release version, builds and tags it.
            
        2.  Bumps all POMs to the next development SNAPSHOT version.
            
        3.  Runs an additional `install` pass (the `completionGoals`) to regenerate all `src/generated/` metadata files (JSON descriptors, configurer sources, endpoint-dsl, etc.) that embed the project version.
            
        4.  Commits the regenerated files together with the SNAPSHOT version POMs in a single "prepare for next development iteration" commit.
            
            Thanks to the regeneration step, no manual "refresh" pull request is needed after the release to bring `src/generated/` up to date (CAMEL-23376).
            
        
    
6.  Perform the release and publish to the Apache staging repository:
    
    ```
    $ ./mvnw release:perform -Prelease
    ```
    
7.  Stage the WinGet payload in the Apache development distribution repository:
    
    -   `release:perform` builds the non-attached WinGet ZIP in its release checkout. Prepare the candidate with the same candidate number used in the vote:
        
        ```
        cd ${CAMEL_ROOT_DIR}/etc/scripts
        ./stage-winget-distro.sh <Camel version> <candidate number> \
          ${CAMEL_ROOT_DIR}/target/checkout/dsl/camel-jbang/camel-launcher/target/camel-launcher-<Camel version>-winget-bin.zip
        ```
        
    -   Review the printed `svn status`, commit the working copy only after checking the ZIP, `.asc`, and `.sha512`, and include the resulting `dist/dev` candidate URL together with the Nexus staging repository URL in the vote email. The WinGet ZIP is not present in the Nexus staging repository.
        
    -   The script prints the candidate’s SHA-512 digest. **Include it in the vote email**: promotion requires it, because the candidate number on its own cannot distinguish the approved candidate from a superseded one (each RC directory carries its own self-consistent `.sha512` and `.asc`).
        
    
8.  Close the Apache staging repository:
    
    -   Log in to [https://repository.apache.org](https://repository.apache.org) with your Apache LDAP credentials. Click **Staging Repositories**, and select `org.apache.camel-xxx` in the list, where `xxx` is your user name and IP. Click **Close** in the toolbar. This closes the repository to further deployments and makes it available for others to view. If you stage several releases together, skip this step until you have staged everything. Enter the name and version of the release in the **Description** field, then click **Close**, so that you can find it later.
        
    
9.  Verify the staged artifacts:
    
    -   Click your repository to see its content in a tree view below. Check that the artifacts are as you expect, and in particular that the `*.asc` (signature) files are there. If something is wrong, right-click your repository and choose **Drop**. Then roll back your release and repeat the process. Note the repository URL: you need it in your vote email.
        
    

## Creating the Release for camel-spring-boot

Release camel-spring-boot after Camel, with the same version. Take these steps:

1.  Get the latest source from Git and check out the branch to build from (`BRANCH_NAME`):
    
    ```
    $ git clone https://gitbox.apache.org/repos/asf/camel-spring-boot.git
    $ cd camel-spring-boot
    $ git checkout BRANCH_NAME
    ```
    
2.  camel-spring-boot uses `camel-dependencies` as its parent. In the root [pom.xml](https://github.com/apache/camel-spring-boot/blob/main/pom.xml), set the version of that parent to the version you just released from the main Camel repository.
    
3.  Perform a license check with [Apache Rat](http://creadur.apache.org/rat/apache-rat-plugin):
    
    ```
    ./mvnw -e org.apache.rat:apache-rat-plugin:check
    grep -e ' !?????' target/rat.txt
    ```
    
    -   The second command lists all files without a valid license header. The list should be empty. Otherwise, add valid license headers and run the commands again before you go on.
        
    
4.  You built the main Camel repository for the release, so the released version is in your local Maven repository. Set the `camel-version` property in the root `pom.xml` to it, and commit.
    
5.  Do a release dry run to check for problems:
    
    ```
    ./mvnw release:prepare -DdryRun -Prelease
    ```
    
    -   The release plugin asks for a release version, an SCM tag and the next development version, as for Camel.
        
    -   Check the generated signature files:
        
        ```
        $ gpg --verify core/camel-spring-boot/target/camel-spring-boot-4.25.0-SNAPSHOT.jar.asc
        gpg: assuming signed data in 'core/camel-spring-boot/target/camel-spring-boot-4.25.0-SNAPSHOT.jar'
        gpg: Signature made ...
        gpg: Good signature from "Your Name <you@apache.org>"
        ```
        
    
6.  Prepare the release:
    
    -   First clean up the dry run results:
        
        ```
        $ ./mvnw release:clean -Prelease
        ```
        
    -   Next prepare the release:
        
        ```
        $ ./mvnw release:prepare -Prelease
        ```
        
    -   This command creates the tag and updates all POM files with the given version.
        
    
7.  Perform the release and publish to the Apache staging repository:
    
    ```
    $ ./mvnw release:perform -Prelease
    ```
    
8.  Close the Apache staging repository:
    
    -   As for Camel, close the staging repository in [https://repository.apache.org](https://repository.apache.org), with the name and version of the release in the **Description** field.
        
    
9.  Verify the staged artifacts, as for Camel, and note the repository URL for your vote email.
    
10.  When the vote has passed:
     
     -   Log in to [https://repository.apache.org](https://repository.apache.org), click **Staging Repositories**, select your `org.apache.camel-xxx` repository and click **Release** in the toolbar. This releases the artifacts.
         
     

## Publishing the Release

1.  When the vote has passed:
    
    -   Log in to [https://repository.apache.org](https://repository.apache.org) with your Apache LDAP credentials. Click **Staging Repositories**, and select `org.apache.camel-xxx` in the list, where `xxx` is your user name and IP. Click **Release** in the toolbar. This releases the artifacts.
        
    
2.  Perform a release in JIRA:
    
    -   Release the version in JIRA: [https://issues.apache.org/jira/plugins/servlet/project-config/CAMEL/versions](https://issues.apache.org/jira/plugins/servlet/project-config/CAMEL/versions)
        
    
3.  Copy the distribution to the Apache dist repository:
    
    ```
    cd ${CAMEL_ROOT_DIR}/etc/scripts
    ./release-distro.sh <Camel version> <temp-directory> <WinGet candidate number> <WinGet SHA-512>
    ```
    
    -   The script exports the voted WinGet ZIP, signature, and SHA-512 checksum from `dist/dev`, verifies them, and adds the exact files to the local `dist/release` working copy. It does not rebuild the ZIP. Review and commit the combined working copy using the commands printed by the script.
        
    -   `<WinGet SHA-512>` is the digest from the vote email. Promotion aborts if the exported candidate does not match it, which is what stops a superseded RC from being promoted by mistake.
        
    -   After the release is available from `[https://archive.apache.org/dist/camel/apache-camel/<Camel](https://archive.apache.org/dist/camel/apache-camel/\<Camel) version>/`, run the JReleaser package preparation. WinGet preparation fails until the archived ZIP is available and byte-identical to the approved local ZIP.
        
    -   Remove the promoted candidate after the release copy is committed:
        
        ```
        svn rm https://dist.apache.org/repos/dist/dev/camel/apache-camel/<Camel version>-rc<WinGet candidate number> \
          -m "Remove promoted Apache Camel <Camel version> WinGet candidate"
        ```
        
    
4.  Copy the SBOMs to the Apache dist repository. The script downloads the CycloneDX SBOMs of the release from Nexus, signs them, and imports them as `apache-camel-<version>-sbom.json` and `.xml`:
    
    ```
    cd ${CAMEL_ROOT_DIR}/etc/scripts
    ./release-sbom.sh <Camel version>
    ```
    
5.  Remove the old distribution version from the Apache dist repository:
    
    ```
    svn rm https://dist.apache.org/repos/dist/release/camel/apache-camel/OLD_CAMEL_VERSION -m "Removed the old release"
    ```
    
6.  Copy the new schema files to the website (see [Publish the schemas](#Publish-xsd-schemas)):
    
    ```
    cd ${CAMEL_ROOT_DIR}/etc/scripts
    ./release-website.sh <Camel version>
    ```
    
    -   The script clones `camel-website` into a temporary folder and copies the schemas into it. Then review, commit and push the changes with the commands it prints.
        
    
7.  Request the Javadoc of the release on [javadoc.io](https://www.javadoc.io), when it is the newest Camel version (not a patch release of an older LTS line). The docs link to `latest` there, and javadoc.io only builds a version when someone requests it:
    
    -   The release must be available from [Maven Central](https://repo1.maven.org/maven2/org/apache/camel/camel-api/).
        
    -   Open `https://www.javadoc.io/versions/org.apache.camel/<module>` for each of the modules the docs link to: `camel-api`, `camel-support`, `camel-core-model`, `camel-core-processor`, `camel-management`, `camel-mock` and `camel-dataset`.
        
    -   Click **Sync from Maven**, select the version, and click **Upload selected**. You do not need an account.
        
    
8.  Merge the release branch back into its base branch (for example, merge `release/4.22.3` into `camel-4.22.x`):
    
    ```
    git checkout BASE_BRANCH
    git pull
    git merge --no-ff release/VERSION
    git push
    ```
    
9.  Delete the local and remote release branch:
    
    ```
    git branch -D release/VERSION
    git push origin --delete release/VERSION
    ```
    

## Publishing camel-cli packages

When the binary artifacts of `camel-launcher` (`camel-launcher-<version>-bin.tar.gz` and `.zip`) are built and staged, `camel-publish.sh` publishes the camel-cli packages with JReleaser. It is one script that you can resume; you do not run it once per destination.

```
cd ${CAMEL_ROOT_DIR}/dsl/camel-jbang/camel-launcher/src/jreleaser/bin
./camel-publish.sh <Camel version> --channel stable|lts [--lts-line X.Y]
```

-   `--channel lts` requires `--lts-line X.Y` (e.g. `--lts-line 4.18`) and targets a versioned Homebrew formula (`apache-camel@X.Y`); `--channel stable` targets the unversioned formula (`apache-camel`).
    
-   Required environment: `GITHUB_TOKEN`, `SDKMAN_CONSUMER_KEY`, `SDKMAN_CONSUMER_SECRET`, `CHOCO_API_KEY`.
    
-   The `homebrew-core` and `winget-pkgs` destinations push to your own fork, not upstream. Fork both repositories first (`gh repo fork homebrew/homebrew-core --clone=false` and `gh repo fork microsoft/winget-pkgs --clone=false`), and configure the `FORK_REMOTE` or `CAMEL_PUB_FORK_REMOTE` git remote that the script uses before you run it.
    

The script publishes to the destinations in this order:

  
| Order | Destination | With `--channel lts` |
| --- | --- | --- |
| 1 | JReleaser package | Yes |
| 2 | Homebrew tap | Yes |
| 3 | Camel website | Yes |
| 4 | WinGet | Yes |
| 5 | Scoop | Skipped: there is no versioned Scoop manifest |
| 6 | SDKMAN | Skipped: SDKMAN only tracks the latest stable release |
| 7 | Chocolatey | Yes |
> **Tip**
> The script records its progress in `target/jreleaser/publish-state.json`. After a partial failure, run the same command again: it resumes from the first destination that did not complete.

The script never merges the pull requests it opens against `homebrew-core` or `winget-pkgs`: when to merge them is up to the maintainers of those projects.

## Publish xsd schemas

-   The XSDs of Spring XML, CXF, Spring Security and XML IO must be pushed to [https://github.com/apache/camel-website/tree/main/static/schema](https://github.com/apache/camel-website/tree/main/static/schema) to make them available to users.
    
-   The YAML DSL JSON Schemas (`camelYamlDsl-<version>.json` and `camelYamlDsl-canonical-<version>.json`) must be pushed to [https://github.com/apache/camel-website/tree/main/static/schema/yaml-dsl](https://github.com/apache/camel-website/tree/main/static/schema/yaml-dsl) in the same commit: llms.txt links the schemas of the latest and LTS releases from there.
    
-   `etc/scripts/release-website.sh` (see above) copies all of them into a camel-website checkout, in the folders they are published from.
    

## Tagging examples

These steps are optional, and you can do them later.

When the release train (Camel and Camel Spring Boot) has been voted and published, tag the examples. The steps are the same for both repositories:

 
| Repository | Version to update in the root `pom.xml` |
| --- | --- |
| [camel-examples](https://github.com/apache/camel-examples) | The version of the `camel-dependencies` parent, and the Camel version properties |
| [camel-spring-boot-examples](https://github.com/apache/camel-spring-boot-examples) | The version of the Camel Spring Boot parent, and the `camel-version` property |

1.  Set the versions in the root `pom.xml` to the released version.
    
2.  Check that everything builds:
    
    ```
    $ ./mvnw clean install
    ```
    
3.  Commit, push, and tag (use `camel-examples-$version` or `camel-spring-boot-examples-$version` as the tag):
    
    ```
    $ git commit -a
    $ git push origin main   # or the branch of the release, for example camel-4.22.x
    $ git tag -a camel-examples-$version -m "$version"
    $ git push origin camel-examples-$version
    ```
    
4.  Advance the versions in the root `pom.xml` to the next version, and replace the old version in the other files of the repository:
    
    ```
    $ find . -type f -not -path './.git/*' -exec sed -i "s/${oldVersion}/${newVersion}/g" {} +
    ```
    
5.  Check that everything builds again:
    
    ```
    $ ./mvnw clean install
    ```