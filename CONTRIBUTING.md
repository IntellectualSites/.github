# Contributing
 
**Table of Contents**
 
- [Newcomers](#newcomers)
- [AI policy](#ai-policy)
- [Useful links](#useful-links)
    - [IDE Configuration](#ide-configuration)
    - [Source code contribution](#source-code-contribution)
    - [API compatibility](#api-compatibility)
    - [Review and merge](#review-and-merge)
    - [Run locally](#run-locally)
    - [FAQ](#Frequently-asked-questions)
 
**Never report security issues on GitHub, public issues or other public channels (Discord etc.), follow the instruction in the [SECURITY.md](https://github.com/IntellectualSites/.github/blob/main/SECURITY.md) to report vulnerabilities in private.**
 
We appreciate any kind of contributions: code, documentation, design, etc. Any contribution counts, and the size does not matter!
 
## Newcomers
 
If you are a newcomer contributor, look for the label `Good first issue`. Issues labeled like that can be resolved without having an in depth knowledge about the codebase you are contributing to.
 
## AI policy
 
We do not accept contributions from autonomous agents or bots, except for those we set up ourselves. This includes pull requests, issues, reviews and comments that were generated and submitted without a human reviewing them first. We close them without review, and may block accounts that mass-submit them.
 
You may use AI tools as an aid, as long as you are the one contributing: disclose in the pull request description that you used them, understand and test every change you submit, and answer review questions yourself. If you cannot explain a change, please do not submit it.
 
The pull request template must be filled out completely and in your own words. We may close pull requests with a missing, empty or incomplete template without review.
 
### IDE Configuration
 
If a project has a code style policy, you can find an `.editorconfig` file in the root directory of the project. If you're using IntelliJ, you can install the `EditorConfig` plugin. Writing or reformatting files now follows our standards.
 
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

### Run locally
To get started, you will need the following software, most of which can be obtained in (most) package managers such as `apt` (Debian / Ubuntu), `homebrew` (macOS / Linux), and more:
- `git` (package `git` everywhere)
- A Java 21 or later JDK (packages vary).
    - [Adoptium](https://adoptium.net/) has builds for most operating systems.
    - If not stated otherwise, our projects make use of Gradle's [Toolchain](https://docs.gradle.org/current/userguide/toolchains.html) feature to allow building with only JRE 8 or later installed. (Gradle will automatically provision JDK 21 for compilation if it cannot find an existing install).
 
If you are on Windows, you can download git [here](https://git-scm.com/downloads). The instructions for Java apply nevertheless.
 
Compiling is done by invoking the steps `clean` and `build` with the project's build tool.
 
## Frequently Asked Questions
 
### My commit doesn't need a build, what do I do?
Well, quite simple: You add `[ci skip]` to the start of your commit subject.
 
This case most often applies to changes to files like `README.md`, this very file (`CONTRIBUTING.md`), the `LICENSE.md` file, and so forth.
