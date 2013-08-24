# Why kochiku?

People who run tests have long wanted to run them on a build server (CI server). People who write tests have also often had problems with test runs taking a long time. Teams with long running testsuite runs have long been breaking them up into multiple parts, so they can throw hardware at the problem, but often this is done in an ad hoc or clumsy way. Kochiku makes it easy to break apart a build into parts, with nice web interfaces to keep track of the parts which in a build.

## Integrations

Kochiku integrates with git repositories stored in github (including github enterprise) or Atlassian Stash. It can automatically build pull requests and link to various web views from the kochiku web interface. In addition to the master branch and pull requests, kochiku can build any git revision on request.

## Installing

Kochiku consists of a centralized server, which