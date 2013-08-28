Running Kochiku in development
------------------------------

It is not necessary to have a farm of workers in order to develop Kochiku. Just run the Kochiku web server
locally.

```sh
# create the database and seed it with dummy data
rake db:setup

# start server
rails server

# optionally spin up a partition worker
QUEUES=high,partition rake resque:work
```

Sometimes, you'll also want to run build jobs; if so also clone the [kochiku-worker][gh-kw] repository.