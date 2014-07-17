The primary feature of Kochiku, build sharding, is configured by a kochiku.yml file that needs to be added to each repository. Kochiku will look for a `kochiku.yml` in the root directory of your project or inside of a config folder (e.g., `project/kochiku.yml`, `project/config/kochiku.yml`).

### Settings

**ruby**: Array list of the ruby versions to execute the full test suite against. Omit this option for a non-ruby build, or if you want to just rely on a `.ruby-version` or `.rvmrc` file.

**log_file_globs**: Array list of globs that the kochiku-worker will be told to upload as log files.

**on_success_script**: The shell command to run in the repo after a build completely passes; this takes precedence over the command specified in the web-UI.

**test_command**: The shell command to run to execute the build; this takes precedence over the command specified in the web-UI.

**targets**: Array list of different test types within the repository.


Each target has the following properties:

**glob**: a ruby-style glob of the files to run as part of this target

**type**: a string which your test script (e.g. `script/ci`) can use to decide how to run tests

**workers** (optional): integer number of shards to divide this target into when partitioning the build

**retry_count** (optional, default 0): if greater than 0, automatically retry a failed shard X times.

**queue_override** (optional): by default, shards are run on either the 'ci' or 'developer' resque queue. If you have a reason to run the test shards on a queue with a different name, use queue_override to specify it. You will need to make sure your kochiku workers are listening for jobs on that queue as well.

**balance** (optional, default round_robin): determines how the test files are sharded. Balance strategies are alphabetically, round_robin, shuffle, size (test file size), and isolated (one file per shard).

**manifest** (optional): pointer to a YAML file within the repository which lists the slowest test files in YAML array format. These files will be evenly distributed across the shards as much as possible.

### Example

```yml
ruby:
  - 2.0.0
  - jruby

log_file_globs:
  - log/test.log

targets:
  - type: unit
    glob: spec/unit/**/*_spec.rb
    workers: 4
    balance: alphabetically
  - type: integration
    glob: spec/integration/**/*_spec.rb
    workers: 1
    balance: shuffle
    retry_count: 2
```