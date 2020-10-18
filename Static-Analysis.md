By using static analysis we plan to eliminate most of the vulnerabilities in our code as they arise. We plan to use tools that integrate with our development environment and support the technologies we use.

## SpotBugs

[SpotBugs](https://spotbugs.github.io/) is a tool for the static analysis of Java programs. We plan to use SpotBugs to analyze the server side code to detect vulnerabilities. The range of bugs the tool can find vary, and can be found [here](https://find-sec-bugs.github.io/bugs.htm). The tool uses various methods including taint analysis or pattern matching to find problematic code snippets.

Some of the checks that are useful to have are:

- [Predictable pseudorandom number generator](https://find-sec-bugs.github.io/bugs.htm#PREDICTABLE_RANDOM)
- [Untrusted servlet parameter](https://find-sec-bugs.github.io/bugs.htm#SERVLET_PARAMETER)
- [Untrusted query string](https://find-sec-bugs.github.io/bugs.htm#SERVLET_QUERY_STRING)
- [Potential SQL/HQL Injection (Hibernate)](https://find-sec-bugs.github.io/bugs.htm#SQL_INJECTION_HIBERNATE)
- and so on...

## SonarCloud

[SonarCloud](https://sonarcloud.io) is a free tool for open-source projects that analyses code written in various languages, including our target languages: Java, C, Kotlin. SonarCloud analysis the software in question using various methods, and reports issues regarding maintainability, reliability, and **security**. We also plan to use this tool to verify our compliance to the secure coding standards ([[see|Secure Coding Standards and Checking Compliance]]). SonarCloud integrates with SpotBugs, so the issues can be summarized and dealt with on a single user interface.

An extensive list of [rules](https://rules.sonarsource.com/) is available, targeting our technologies:

- Server side
  - [Java](https://rules.sonarsource.com/java)
  - [Spring](https://rules.sonarsource.com/java/tag/spring)
  - [Hibernate](https://rules.sonarsource.com/java/tag/hibernate)
- Native component
  - [C](https://rules.sonarsource.com/c/tag/leak)
  - [DoS](https://rules.sonarsource.com/c/tag/denial-of-service)
  - [Overflow](https://rules.sonarsource.com/c/tag/overflow)
  - [Leak](https://rules.sonarsource.com/c/tag/leak)
- Client side
  - [Java](https://rules.sonarsource.com/java)
  - [Kotlin](https://rules.sonarsource.com/kotlin)
  - [Android](https://rules.sonarsource.com/java/tag/android)

SonarCloud issues a severity to each rule violation based on factoring in *"Murphy's Law without predicting Armageddon"*, thereby the development team can focus on the more pressing issues. See more about the general guidelines [here](https://docs.sonarqube.org/latest/user-guide/rules/)