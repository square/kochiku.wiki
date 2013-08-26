There are several ways to start a build on Kochiku. Some of the methods are automatic and happen in the background and some of them are manual, initiated by a user.

### Automatic methods

Important: In order for Kochiku to be aware that new commits have occurred you need to add a web hook to your Git server to notify Kochiku.

If you are using Github, view the instructions for [Adding a Webhook](https://help.github.com/articles/post-receive-hooks#adding-a-webhook). Configure the webhook to post to http://YOUR-KOCHIKU-HOST/pull-request-builder.

#### New commits are pushed to Master

If the repository is configured in Kochiku with the "build on push" option enabled, Kochiku will start a new build when new commits are pushed to the master branch.

#### A new pull request is created

If the repository is configured in Kochiku with the "build pull-requests" option enabled, Kochiku will start a new build when a new pull request is created or changed. Every time a push occurs on a branch with an open pull request, Kochiku will start a new build for that branch.

### Manual methods

#### kochiku-build script

kochiku-build is a shell script you can run to start a build. Copy [kochiku-build.sh.sample](https://github.com/square/kochiku/blob/master/script/kochiku-build.sh.sample) to somewhere on your path, and edit it with the hostname of your kochiku server. To start a build you can execute kochiku-build from any repository on your computer that has been added to Kochiku.

Starting a build with this script will create a "developer" project within the repository. These projects are prefixed with the hostname of the computer initiating the build. The purpose of this is to separate developer builds from the CI builds of the master branch.

#### Click build button in the user interface

In the main project for a repository, there is a Build button which means to build the master branch. For developer projects there is a similar button, but with a text box in which you put the git revision that you want to build.
