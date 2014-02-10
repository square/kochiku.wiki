Thank you for your interest in improving Kochiku. Here are some instructions to get you up and running quickly.

Contribution Agreement
----------------------

Kochiku is developed and maintained by engineers at [Square, Inc](https://squareup.com). Square requests that any developers who wish to make open source contributions to Kochiku first sign Square's (super simple) [Individual Contributor License Agreement (CLA)](https://spreadsheets.google.com/spreadsheet/viewform?formkey=dDViT2xzUHAwRkI3X3k5Z0lQM091OGc6MQ&ndplr=1).

Developers only have to sign the CLA once ever.

Running Kochiku in development
------------------------------

### Dependencies

* Ruby 2.1
* MySQL >= 5.0
* Redis >= 2.2

### Running the server and the partitioning worker

After you have the above databases installed and running, the second step is to clone the Kochiku repo to anywhere on your machine and cd into it.

```sh
# install Kochiku's gems
gem install bundler
bundle install

# create the database and seed it with dummy data
rake db:setup

# start the web server
rails server

# optionally spin up a partition worker
QUEUES=high,partition rake resque:work
```

### Running a Kochiku Worker

Start by cloning the [kochiku worker](https://github.com/square/kochiku-worker) repo to anywhere on your machine and cd into it.

```sh
# run a worker; '*' means the worker will run jobs placed on any queue
QUEUE='*' rake resque:work
```

Running the tests
-----------------

```sh
# from the top level of the kochiku repository

# create kochiku_test mysql database
rake db:test:prepare

bundle exec rspec
```