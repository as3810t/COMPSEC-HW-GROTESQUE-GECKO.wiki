To enforce code quality and security rules defined in [[Quality Gates]], we plan to use the functionality provided by GitHub.

## CI/CD

GitHub provides continuous integration and deployment features called [GitHub Actions](https://github.com/features/actions). We will utilize this feature to check whether the committed code builds, and to execute static analysis on them.

## Checks

We plan to use [SonarCloud](https://sonarcloud.io) for measuring code quality and code security ([[see|Static Analysis]]) as well as enforcing the secure coding standards ([[see|Secure Coding Standards and Checking Compliance]]).

SonarCloud integrates with GitHub ([see](https://github.com/apps/sonarcloud)) in a manner that it provides feedback on code quality and security (as well as badges) for each commit and pull request. The review on pull requests is also emitted as a [status check](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/about-status-checks) which can be used to block the merging of pull requests until the issues are fixed.

## Brahch protection rules

The master branch can only contain code that passes the [[Quality Gates]]. To enforce this rule, we will use GitHub's [branch protection rules](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/configuring-protected-branches) in the following manner:

Code can only be merged to the master branch, if:
- The SonarCloud status check passes
- The pull request was reviewed and approved by at least one person, who did not contributed to the pull request.

## Dependabot

We will utilize GitHub's [Dependabot](https://dependabot.com/), that is able to analyze the dependencies of our project (by integrating with Gradle and Maven), and check the dependencies whether they are outdated, or contain well-known security flaws. If such dependency is found, Dependabot notifies the developers, and if a new version of the insecure dependency is released, creates a pull request updating the dependency automatically.