# Contributing

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Thank you for your interest in contributing to Apache Camel. Everyone is welcome to take part.

A code change goes like this:

1.  [Find something to work on](#_finding_something_to_work_on), or [report what does not work](#_reporting_a_bug_or_problem).
    
2.  For a large change, [open a Jira ticket and talk about your plan first](#_larger_or_far_reaching_code_contributions).
    
3.  [Fork the repository, and create a branch](#_working_on_the_code).
    
4.  Change the code [with a test](#_testing_the_changes), and the documentation when the behavior changes.
    
5.  [Build](#_building_the_code) the modules you changed without `-Dquickly`. This runs the tests and [formats the code](#_formatting_the_code).
    
6.  [Open a pull request](#_submitting_your_contribution), and answer the questions of the reviewers.
    

For a change of the documentation, start with [Working on the documentation](#_working_on_the_documentation).

## Expectations

We want a safe and friendly community, so we ask the following of everyone who contributes.

### Valid Profile Requirements

To ensure the integrity of our project, all contributors are required to have a valid profile. A valid profile means:

-   Your real name is provided
    
-   You have a legitimate email address associated with your profile
    
-   If you created your account recently (within the last month), please reach out to us on the [#camel-core-dev channel on Zulip](https://camel.zulipchat.com) to confirm your identity before making any contributions
    

> **Note**
> Everyone who participates in an Apache Community must follow the [ASF Code of Conduct](https://www.apache.org/foundation/policies/conduct). Please make sure you read it before contributing.

### Small contributions

To maintain the quality and coherence of our project, we expect contributions to be **focused and small** in scope. This means that each contribution should:

-   Address a single specific issue or feature
    
-   Be limited in size and complexity to avoid overwhelming other contributors or the community as a whole
    

### Larger or far-reaching code contributions

Inevitably, some changes may be far-reaching or may require adding a significant amount of code.

> **Note**
> Larger contributions, regardless of being to existing code or new code, also require opening a ticket on [Jira](https://issues.apache.org/jira/projects/CAMEL/summary).

For larger contributions to **existing code** that **require significant changes** or have far-reaching implications, please discuss your plans with us in advance. You can do this by:

-   Posting on our dev mailing list to gather feedback and input from the community
    
-   Joining discussions on the Zulip chat to ensure everyone is aligned on the proposal
    

For larger contributions of **new code**, such as a new component or feature, that are more isolated from the rest of the code, it is easier to get them accepted. For these, the Jira ticket may be enough.

These measures are in place due to recent social-based attacks on open-source projects. By following these guidelines, we can:

-   Increase security by limiting potential vulnerabilities
    
-   Foster a sense of trust and accountability within our community
    
-   Encourage open and transparent communication among contributors
    

We appreciate your understanding and cooperation in maintaining a safe and productive environment for everyone involved in the project.

If you have any questions or concerns about these expectations, please don’t hesitate to reach out to us on the Zulip chat or dev mailing list.

## Finding something to work on

You do not have to be an expert, and a community is much more than code:

-   Read the documentation. When something confuses you, tell us, or suggest a better text.
    
-   Look at the [issues that are easy to resolve](https://issues.apache.org/jira/issues/?filter=12348073), and the [issues that need help](https://issues.apache.org/jira/issues/?filter=12348074).
    
-   Look at the [issue tracker](https://issues.apache.org/jira/browse/CAMEL) for other bugs, wishes and planned work.
    
-   Fix something that you ran into yourself.
    

Leave a comment on the issue, so that others know you work on it.

When you are not sure how to start, ask. Say what you want to change, what you tried, and what did not work. One or two sentences are enough.

Camel often takes part in [Google Summer of Code](https://summerofcode.withgoogle.com/) and [Outreachy](https://www.outreachy.org/). To join one of these, follow the rules and the schedule of the program.

## Getting in touch

Apache Camel is an Apache Software Foundation project. We do all communication in the open on the project mailing lists. You can [read more on the reasoning behind this](https://www.apache.org/foundation/mailinglists.html) to get a better understanding of this.

> **Note**
> All communication is subject to the [ASF Code of Conduct](https://www.apache.org/foundation/policies/conduct.html).

There are various ways of communicating with the Camel community.

Subscribe to the developer’s mailing list for questions and guidance about how to contribute. To subscribe to the developer’s mailing list, you can send an e-mail to [dev-subscribe@camel.apache.org](mailto:dev-subscribe@camel.apache.org).

You can check the [mailing-list](/community/mailing-list/) page for more information about Camel mailing lists and information about how to subscribe to each of them.

You can also reach us on the [Zulip chat](https://camel.zulipchat.com).

## Reporting a bug or problem

The Camel Core project uses the [Apache Foundation Jira instance](https://issues.apache.org/jira/browse/CAMEL) for tracking issues, tasks, and feature requests.

When creating a ticket on our issue tracker, please try to follow these guidelines:

-   Please describe the bug/issue clearly.
    
-   Be as specific as possible.
    
-   Provide as much information as you have.
    
-   Attach any files containing details about your problem: logs, pictures, and screenshots are welcome.
    
-   When reporting a bug, provide a reproducer or describe the steps to reproduce the problem.
    

### Providing a reproducer

Providing a reproducer can greatly increase the chances of your request being handled quickly.

There are few ways you can provide a reproducer:

-   Create a JUnit test case that reproduces the problem. You can look at some of the existing [unit test cases](https://github.com/apache/camel/tree/main/core/camel-core/src/test/java/org/apache/camel) to learn about how to create one.
    
-   Create a sample project that reproduces the issue.
    
-   Provide route files, Kamelets or any other file we can run with Camel CLI.
    

#### Providing a good reproducer

We appreciate all reproducers, but there are a few tips that can make us appreciate it even more!

-   Reproducers provided as tests to Camel Core code base are easier for the community to work with than external applications.
    
    -   Make sure to check the "Making a good contribution" section below for more details.
        
    
-   When an external application is required, reduce debugging friction:
    
    -   Use the plain Camel Core (i.e.: if it’s a problem on Camel Core, avoid creating a reproducer based on Camel Quarkus, Camel Spring Boot and others).
        
    -   Use Java: the Camel Core is written in Java and that’s the language the community is most familiar with.
        
    
-   Reproducers using Camel CLI are also highly helpful.
    

> **Note**
> You can easily create an external reproducer using the following command:
>
> ```bash
> mvn archetype:generate -B \
>     -DarchetypeGroupId=org.apache.camel.archetypes \
>     -DarchetypeArtifactId=camel-archetype-java \
>     -DarchetypeVersion=4.24.0 \
>     -Dpackage=org.apache.camel \
>     -DgroupId=org.apache.camel.reproducer \
>     -DartifactId=reproducer-for-my-issue \
>     -Dversion=1.0.0-SNAPSHOT
> ```
>
> Replace the version in `-DarchetypeVersion=4.24.0` with the version of Camel you report the bug for.

> **Note**
> You will need an account to create or comment on JIRA issues. ASF JIRA does not allow self-registration. You can request an account at [ASF’s self-serve portal](https://selfserve.apache.org/jira-account.html).

## Working on the documentation

Documentation is extremely important to help users make the most of Apache Camel, and it’s probably the area that needs the most help!

If you are interested in helping the documentation effort, whether it’s just to fix a page here or there, correct a link or even write a tutorial or improve existing documentation, please do dive in and help! Most of the documentation is managed in the same repositories as the related source code, so the process is similar to working on the code.

For more details, please refer to [Improving the Documentation Guide](improving-the-documentation.md) in the User Manual.

## Working on the code

We recommend forking the code from the [camel GitHub repository](https://github.com/apache/camel/).

```bash
git clone https://github.com/your-github/camel.git
cd camel
git remote add upstream https://github.com/apache/camel.git
```

Alternatively, if you are using the [GitHub CLI](https://cli.github.com):

```bash
gh repo fork apache/camel
cd camel
```

Then, create a branch to work on your changes:

```bash
git switch -c my-new-feature
```

> **Note**
> If you are an Apache Camel committer, then you may also clone the [ASF git repo](https://gitbox.apache.org/repos/asf/camel.git).

## Building the code

To build Camel 4, you need Java 21 or newer and Apache Maven 3.9.12 or newer (or the Maven Wrapper `mvnw` of the repository).

The following command does a fast build, without tests:

```bash
mvn clean install -Dquickly
```

See [Building Camel](building.md) for the other build commands.

> **Tip**
> If the build of a component fails with `Empty doc for option: [OPTION], parent options: <null>` after you added an option, add a `description` to its `@UriParam`, `@UriPath` or `@Metadata` annotation. The annotation is the only source of the documentation of an option.

## Testing the changes

Every change needs tests. Writing them involves three things:

-   simulating the infrastructure the test needs (JMS brokers, Kafka, and so on),
    
-   writing testable code,
    
-   the test logic itself.
    

Naturally, there is no rule of thumb for how the code changes, and test logic should be written. The [Testing](testing.md) page in the User Manual provides detailed information and examples for writing Camel unit tests.

Concerning simulating the test infrastructure, Camel has a growing library of reusable components that can be helpful: the [test infra components](test-infra.md). These components are located in the test-infra module and provide support for simulating message brokers, cloud environments, databases, and much more.

Using these components is usually as simple as registering them as JUnit extensions:

```java
@RegisterExtension
static NatsService service = NatsServiceFactory.createService();
```

Then you can access the service by using the methods and properties provided by the services. This varies according to each service.

To write a new test-infra service, see [Test Infra](test-infra.md). The [Testing Camel](testing-camel.md) page has the naming conventions and the rules that keep tests stable on CI.

## Formatting the code

A build without `-Dquickly` formats the code and sorts the imports. To do only that, run:

```bash
mvn formatter:format impsort:sort
```

## Verifying the coding style

To check the format without changing the files, build with the `-Psourcecheck` profile:

```bash
mvn clean install -Psourcecheck
```

Run this check before you submit a pull request, only in the modules you changed. For example, after a change in the camel-ftp component:

```bash
cd components/camel-ftp
mvn clean install -Psourcecheck
```

## Submitting your contribution

Open a pull request (PR) on GitHub, in the browser or with the [GitHub CLI](https://cli.github.com/manual/gh_pr_create):

```bash
git push -u origin my-new-feature
gh pr create --title "CAMEL-9999: My new awesome Camel feature" --body "This introduces the new awesome feature described on CAMEL-9999"
```

-   When there is a Jira issue, put its number at the start of the title and of the commit message, such as `CAMEL-9999: Some message goes here`.
    
-   Say what the problem is, how your change solves it, and why you chose this way.
    
-   Name everything you are not sure about, such as side effects.
    

GitHub Actions builds the pull request, and runs the tests. One or more of the [Camel committers](/community/team/) review it. They may ask questions, or ask for changes.

### Making a good contribution

-   Less is more:
    
    -   Avoid creating unnecessary Maven profiles (i.e.; to enable/disable tests)
        
    -   Avoid creating custom surefire/failsafe configurations (use defaults as much as possible)
        
    
-   Ensure that the unit tests include proper assertions.
    
-   Avoid simply outputting changes to the standard output/error or just logging (tests **must** have assertions).
    
-   Please also avoid unnecessary changes, like reordering methods and fields, which will make your PR harder to review.
    
-   When submitting a performance improvement, providing JMH test data as evidence or adding a JMH-based test on the [camel-performance-tests](https://github.com/apache/camel-performance-tests/) repository is strongly recommended.
    
-   Be responsive, assume good intent and respect the [Code of Conduct](https://www.apache.org/foundation/policies/conduct.html)
    
-   When contributing components, please make sure that their dependencies are available in the [Maven Central](https://search.maven.org). We do not accept contributions if the dependencies are not publicly available.
    
-   Do read the [Testing Camel](testing-camel.md) page to learn about naming convention and other practices that may be required
    

Following these guidelines will help you in getting your contribution accepted.

### Rebase the code

Reviewers may ask you to rebase, when your branch started from a version of Camel that is too old:

```bash
# Get the latest changes of Camel (git remote -v shows if you have the upstream remote)
git fetch upstream

# Put your commits on top of them (replace your-branch with the branch you are working on)
git rebase upstream/main your-branch

# Update the pull request
git push --force-with-lease origin your-branch
```

### Edit the commit message

```bash
# Amend the commit. This opens the default text editor (usually vim) so you can write the commit message.
git commit --amend

# After saving the changes, push them to the repository (replace your-branch with the branch you are working on)
git push --force-with-lease origin your-branch
```

## After the merge

The [continuous integration of Apache](https://ci-builds.apache.org/job/Camel/) builds Camel again after the merge, also with other JDKs and on other platforms (such as PowerPC and s390x). Look there to see that your change has no side effects.

The code is also analyzed with [SonarQube](https://sonarcloud.io/project/overview?id=apache_camel). You are welcome to look at its reports, and to suggest fixes.

## AI-assisted contributions

Contributors using AI coding assistants (such as [Claude Code](https://github.com/anthropics/claude-code) or similar tools) can take advantage of the project rules in the `.oss-ai-helper-rules/` directory and the `CLAUDE.md` file at the repository root.

These files provide AI agents with project-specific context such as build commands, code style restrictions, branching conventions, issue tracker details, and contribution guidelines. They are maintained as part of the repository so that AI-assisted contributions follow the same standards as manual ones.

The `.oss-ai-helper-rules/` files are designed for use with the [OSS Helper](https://github.com/Open-Harness-Engineering/ai-agents-oss-helper) toolset, which provides ready-made skills for common contribution tasks (fixing issues, creating PRs, running CI checks, and more).

### Attribution

Pull requests that include AI-generated code **must** provide proper attribution. AI coding agents should be configured to add co-authorship trailers to commits (e.g., `Co-authored-by`). For example, Claude Code supports this via its [attribution settings](https://code.claude.com/docs/en/settings#attribution-settings).

PR descriptions for AI-assisted contributions should also clearly identify the AI tool used.

## Becoming a committer

Once you have been involved with the community for a while, and your work is good, the Camel PMC may vote to invite you to be a committer. This is not only about code: helping others on the [mailing lists](/community/mailing-list/) and the chat, improving the documentation, and working on the issue tracker count as well.

You get the invitation by email, with instructions on how to proceed. When you have accepted it:

-   Read the [guide for new committers](https://www.apache.org/dev/new-committers-guide.html) of the Apache Software Foundation, and its information [for committers](https://www.apache.org/dev/committers.html).
    
-   Add yourself to the [Team](/community/team/) page.
    
-   Send your JIRA and GitHub usernames to the dev mailing list, to get the permissions you need there.