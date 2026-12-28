# Contributing

**Table of Contents**

- [Newcomers](#newcomers)
- [AI policy](#ai-policy)
- [Development](#development)
    - [Run locally](#run-locally)
    - [IDE configuration](#ide-configuration)
    - [Source code contribution](#source-code-contribution)
    - [API compatibility](#api-compatibility)
    - [Review and merge](#review-and-merge)
- [Frequently asked questions](#frequently-asked-questions)

**Never report security issues in public issues, pull requests or other public channels (Discord etc.). Use the private "Report a vulnerability" form on GitHub instead, as described in [SECURITY.md](https://github.com/IntellectualSites/.github/blob/main/SECURITY.md).**

We appreciate any kind of contribution: code, documentation, design, etc. Every contribution counts, no matter the size!

## Newcomers

If you are new to a project, look for issues with the label `Good first issue`. You can resolve them without in-depth knowledge of the codebase.

## AI policy

We do not accept contributions from autonomous agents or bots, except for those we set up ourselves. This includes pull requests, issues, reviews and comments that were generated and submitted without a human reviewing them first. We close them without review, and may block accounts that mass-submit them.

You may use AI tools as an aid, as long as you are the one contributing: disclose in the pull request description that you used them, understand and test every change you submit, and answer review questions yourself. If you cannot explain a change, please do not submit it.

The pull request template must be filled out completely and in your own words. We may close pull requests with a missing, empty or incomplete template without review.

## Development

### Run locally

You need `git` and a Java 25 JDK, for example from [Adoptium](https://adoptium.net/).

Most of our projects use Gradle and include the Gradle wrapper, so you don't need to install Gradle yourself. To compile a project and run its tests, run:

```sh
./gradlew clean build
```

On Windows, use `gradlew.bat clean build`.

### IDE configuration

If a project has a code style policy, you can find an `.editorconfig` file in the root directory of the project. If you're using IntelliJ, you can install the `EditorConfig` plugin. Your IDE then follows our code style when you write or reformat files.

### Source code contribution

- For larger contributions create an issue for any required discussion
- Implement the solution on a branch in your fork that is **not the main branch**
- Once you're done, create a pull request. GitHub will request a review from a maintainer automatically.
    - Remember to title your pull request properly, as it is used for release notes.
    - Please raise one PR for one issue or enhancement you're working on. The smaller the PR change is, the easier and faster it is to review. We don't mind receiving several minor PRs.

### API compatibility

Other plugins depend on our API, including ones we cannot see. We accept breaking changes when they are needed, but avoid them where possible:

- Don't change the signature or behavior of public methods. Add a new method and deprecate the old one instead.
- Annotate deprecated methods with `@Deprecated(since = "TODO")`, or `@Deprecated(forRemoval = true, since = "TODO")` if they are going to be removed, and point to the replacement with `@deprecated Use {@link #newMethod}` in the javadocs.
- Add javadocs with `@since TODO` to new public methods and fields. We replace `TODO` with the version when releasing.

### Review and merge

- Pull requests from outside contributors need one approval from a project developer or maintainer. Maintainers may merge their own changes.
- We squash pull requests by default, so there is no need to clean up your commit history.

## Frequently asked questions

### My commit doesn't need a build, what do I do?
Add `[ci skip]` to the start of your commit subject.

This mostly applies to changes to files like `README.md`, `CONTRIBUTING.md` or `LICENSE.md`.
