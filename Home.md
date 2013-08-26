# Why kochiku?

People who run tests have long wanted to run them on a build server (CI server). People who write tests have also often had problems with test runs taking a long time. Teams with long running testsuite runs have long been breaking them up into multiple parts, so they can throw hardware at the problem, but often this is done in an ad hoc or clumsy way. Kochiku makes it easy to break apart a build into parts, with nice web interfaces to keep track of the parts which in a build.

## Integrations

Kochiku integrates with git repositories stored in github (including github enterprise) or Atlassian Stash. It can automatically build pull requests and link to various web views from the kochiku web interface. In addition to the master branch and pull requests, kochiku can build any git revision on request.

TODO: somewhere (probably later) talk about what needs to be set up. application.yml, hook on github side, what else?

## Installing

Kochiku consists of a centralized server, which partitions jobs and enqueues each of the parts into job queues, and a potentially large number of workers, which take jobs from that queue and run them. You'll need to install an SQL database (MySQL is well tested but others probably work), Redis (which is used for resque jobs), and have a server on which you can run rails. See the README file in the kochiku repository for more details.

## How to use kochiku
(pull requests, script/kochiku, explain main vs branch builds, what else?)
