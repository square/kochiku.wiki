The primary feature of Kochiku, build sharding, is configured by a kochiku.yml file that needs to be added to each repository. Kochiku will look for a `kochiku.yml` in the root directory of your project or inside of a config folder (e.g., `project/kochiku.yml`, `project/config/kochiku.yml`).

### Project Settings

**ruby**: Array list of the ruby versions to execute the full test suite against. Omit this option for a non-ruby build, or if you want to just rely on a `.ruby-version` or `.rvmrc` file.

**log_file_globs**: Array list of globs that the kochiku-worker upload as log files.

**on_success_script**: The shell command to run in the repo after a build completely passes; this takes precedence over the command specified in the web-UI.

**test_command**: The shell command to run to execute the build.

**partitioner**: Select partitioning logic specific to your project. Currently the only supported partitioners are `maven` and the default, ruby-centric partitioner. [(More on the Maven Partitioner here.)](https://github.com/square/kochiku/wiki/Maven-Partitioner)

**targets**: Array list of different test types within the repository.

### Target Settings

Each target has the following properties:

**type**: a string which your test script (e.g. `script/ci`) can use to decide how to run tests.

**glob**: a ruby-style glob of the files to run as part of this target.

**log_file_globs**: Array list of globs that the kochiku-worker upload as log files. The value of `log_file_globs` on the target overrides the project level `log_file_globs`, if one has been set.

**workers** (optional, default 1): integer number of shards to divide this target into when partitioning the build.

**retry_count** (optional, default 0): if greater than 0, automatically retry a failed shard X times.

**queue_override** (optional): by default, shards are run on either the 'ci' or 'developer' resque queue. If you have a reason to run the test shards on a queue with a different name, use queue_override to specify it. You will need to make sure your kochiku workers are listening for jobs on that queue as well.

**balance** (optional, default round_robin): determines how the test files are sharded. Balance strategies are alphabetically, round_robin, shuffle, size (test file size), and isolated (one file per shard).

**manifest** (optional): pointer to a YAML file within the repository which lists the slowest test files in YAML array format. These files will be evenly distributed across the shards as much as possible.

### Example

```yml
language: ruby
ruby:
  - 2.0.0
  - jruby

test_command: 'script/ci'

log_file_globs:
  - log/*.log

targets:
  - type: unit
    glob: spec/unit/**/*_spec.rb
    workers: 4
    balance: round_robin
    log_file_globs:
      - log/test.log
  - type: integration
    glob: spec/integration/**/*_spec.rb
    workers: 1
    balance: round_robin
    retry_count: 2
```

### Example: The Minimal `kochiku.yml`

This is the bare minimum you need to stand up CI tests in Kochiku:

```
test_command: 'script/ci'
targets:
  - type: unit
```

You can put whatever you like for the `type` value of the target. It'll be set as the value of the `TEST_RUNNER` environment variable when Kochiku runs your `script/ci` script if you want to use it, but you can ignore it if you like.