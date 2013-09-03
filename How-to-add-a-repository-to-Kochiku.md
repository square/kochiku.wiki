Adding a repository is done through Kochiku's web interface. To get to the new repository page, click the "Repositories" link in the top right and then the "Add repository" link.

Fill out the form fields to add your repository to Kochiku.

For information about configuring your repository for Kochiku, take a look at the [[kochiku.yml]] page.

### The test command

If your test suite requires any setup, it's best to create a shell script inside of your repository and set the test command to your shell script. This script is responsible for setting up your environment from scratch. This is a simple example for a Rails project that uses RSpec: 

```sh
#!/usr/bin/env bash
set -x

export RAILS_ENV=test

function install_bundler() {
  gem install bundler -v 1.3.5 --conservative
}

function install_gems() {
  bundle check || bundle
}

function prepare_database() {
  bundle exec rake db:drop db:create db:migrate --trace
}

function prepare_and_run() {
  install_bundler &&
  install_gems &&
  prepare_database &&
  bundle exec rspec $(echo $RUN_LIST | tr ',' ' ')
}

prepare_and_run
success=$?
exit $success
```

Kochiku will make the following environment variables available to your shell script:

* `TEST_RUNNER`: The target that was specified in kochiku.yml. An example value would be `rspec` or `cucumber`.
* `RUN_LIST`: A comma delimited list of test files to be executed with this build part.
* `GIT_COMMIT`: The ref for the git commit under test.
* `GIT_BRANCH`: Will contain the branch name if a build was requested for a particular branch.

### How do I tag a green build?

Kochiku can update a git tag or branch after a green build for you automatically. On your repositories settings page simply choose tags or branches add a comma separated list of tags.

### What if I need to run a script after my build succeeds?

Kochiku supports this via the "On a green CI build run:" setting. This script will only be run once per successful build.