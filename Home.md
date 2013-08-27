## Why Kochiku?

People who run tests have long wanted to run them on a build server (CI server). People who write tests have also often had problems with test runs taking a long time. Teams with long running test suite runs have long been breaking them up into multiple parts, so they can throw hardware at the problem, but often this is done in an ad hoc or clumsy way. Kochiku makes it easy to break apart a build into parts, with nice web interfaces to keep track of the parts which in a build.

## Integrations

Kochiku integrates with git repositories stored in Github (including Github Enterprise) or Atlassian Stash. Integration with a git server allows Kochiku to automatically run the test suite for pull requests and all commits to the master branch. Additionally, Kochiku can build any git revision on request.

At this time, Kochiku expects your Git repo to be hosted on Github or Stash in order for everything to work correctly. Support for using a headless git server is coming very soon.

## Installing

Kochiku consists of a centralized server, which partitions jobs and enqueues each of the parts into job queues, and a potentially large number of workers, which take jobs from that queue and run them. You'll need to install MySQL, Redis, and have a server on which you can run Rails.

For detailed instructions read **[[Installation & Deployment]]**

## How to use Kochiku

- [[How to add a repository to Kochiku]]
- [[How to initiate a build on Kochiku]]