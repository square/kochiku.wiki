## Purpose
The Maven Partitioner was built into kochiku to assist in distributed builds for repositories containing multiple maven modules. It uses knowledge of maven's pom files to determine the present modules and group them to be run on different machines. Because of the rigid dependency structure present in java projects, the partitioner can also identify subsets of modules that need to be tested based on the changes being built. This partitioner calculates a dependency graph based on the modules in the repository and enqueues builds for only the changed modules and modules dependent on them; this can significantly reduce the number of tests run for a build or pull request, without losing any ability to track errors caused by changes upstream in the dependency tree.

## Repository Set Up
TODO: Explain organization of pom files.

## kochiku.yml Configurations
TODO: Document maven_settings.