## Kochiku Web Server Installation



## Kochiku Worker Installation

Kochiku worker is setup and deployed by Capistrano. In order to deploy you will need to set the location of your kochiku web server, redis server, and hostnames of worker machines in `kochiku-worker/config/application.yml`.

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