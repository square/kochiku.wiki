This page is meant to detail changes that are made to Kochiku for the benefit of people running their own Kochiku deployments. Since Kochiku is not versioned and users are expected to track the master branch, it is vital to know what has changed when preparing to deploy the latest commit on master.

***

01/30/2014:

Kochiku migrated from Rails 3.2 to Rails 4. If you deploy with Capistrano, when performing the Kochiku deploy upgrading from Rails 3 to Rails 4 you will run into an asset pipeline + capistrano conflict. Follow the instructions on the [Capistrano wiki (Upgrading to Rails 4)](https://github.com/capistrano/capistrano/wiki/Upgrading-to-Rails-4) for a resolution. The gist of it is that you will need to remove the `shared/assets/manifest.yml` file and start the deploy again.

01/29/2014:

* The 'auto merge' feature has been renamed internally to merge_on_success which is (hopefully) more descriptive.
* A boolean flag has been added to the repositories table called `allows_kochiku_merges`. This controls whether Kochiku users can request Kochiku to automatically merge their branch if the tests pass (the aforementioned auto merge feature). The setting can be changed on the repositories edit page.