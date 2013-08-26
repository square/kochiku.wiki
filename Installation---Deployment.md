### MySQL Installation

It is up to you to figure out how to install MySQL on your server. Any version greater than or equal to MySQL 5.0 should be fine.

Once MySQL is installed, you'll need to create a kochiku database as well as a kochiku MySQL user. The connection details go in config/database.production.yml. It is recommended that you copy the sample file from `config/database.production.yml.sample` to `config/database.production.yml` and edit the config. During a deploy of the Kochiku web server, `config/database.production.yml` is copied from the machine deploying to the server at `config/database.yml`.

### Redis Installation

Kochiku requires Redis because it is the datastore that backs its job system built on [Resque](https://github.com/resque/resque). It is up to you to figure out how to install Redis on your server. Any version greater or equal to Redis 2.2 should be fine.

Redis does not require any configuration as long as it is running on the default port (6379) and on the same server as Kochiku Web. You would need to edit kochiku source to run on a different host or port.

### Kochiku Web Server Installation

Kochiku is a Ruby on Rails project that is deployed with Capistrano. All of the configuration is handled by a `application.yml` file inside the `config` directory. You will need to maintain changes to this file on your Kochiku server. There are several options for this. Two that we can think of are: A) place `application.yml` within Capistrano's shared directory and create a symlink to it from `config/application.yml` B) fork Kochiku to your private git server and commit your modifications to `application.yml`.

Before the Capistrano deploy will work, you will need to copy `config/deploy.custom.rb.sample` to `config/deploy.custom.rb` and set the host value for `kochiku_host`. If you need to customize the deploy further you can also add additional Capistrano tasks or override any of the ones defined in `config/deploy.rb`.

### Kochiku Worker Installation

Kochiku worker is setup and deployed by Capistrano. In order to deploy you will need to set the location of your kochiku web server, redis server, and hostnames of worker machines in `kochiku-worker/config/application.yml`. During the deploy, the values inside your local `config/application.yml` are written to a file called `config/kochiku-worker.yml` on each worker host.

You may need to customize the capistrano deploy. To do this, you should create a `config/deploy.custom.rb` with additional capistrano tasks or to override any of the ones defined in `config/deploy.rb`. There is a sample override file at `config/deploy.custom.rb.sample` that you can start from.

```
cp config/deploy.custom.rb.sample config/deploy.custom.rb
```

```
git clone https://github.com/square/kochiku-worker.git
gem install bundler
bundle install
# update config/application.yml
cap deploy
```