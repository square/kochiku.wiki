This page is meant to detail changes that are made to Kochiku for the benefit of people running their own Kochiku deployments. Since Kochiku is not versioned and users are expected to track the master branch, it is vital to know what has changed when preparing to deploy the latest commit on master.

***

**04/15/2014:**

Remove ability to have Kochiku update a tag instead of a branch after a green build. Tags are not meant to be updated so it was a mistake that this was added in the first place. [#67](https://github.com/square/kochiku/pull/67)

Remove support for `append_type_to_queue` in kochiku.yml. This was an undocumented feature that was used to a limited capacity within Square. [#68](https://github.com/square/kochiku/pull/68)

Remove command_flag column from repositories table and target_name column from builds table. The command flag feature is a relic from Kochiku's beginnings that should have been removed a long time ago. If for some reason you were using it, move your flags into the test_command field or your build script. [#69](https://github.com/square/kochiku/pull/69)

**01/30/2014:**

Kochiku migrated from Rails 3.2 to Rails 4. If you deploy with Capistrano, when performing the Kochiku deploy upgrading from Rails 3 to Rails 4 you will run into an asset pipeline + capistrano conflict. Follow the instructions on the [Capistrano wiki (Upgrading to Rails 4)](https://github.com/capistrano/capistrano/wiki/Upgrading-to-Rails-4) for a resolution. The gist of it is that you will need to remove the `shared/assets/manifest.yml` file and start the deploy again.

Ruby 2.1 is now the recommended Ruby version. Kochiku still works with Ruby 1.9 or 2.0 but at this point Square is testing and deploying it with Ruby 2.1.

`/repositories/ID/build-ref` was changed to support the [Stash Post-Receive Webhook Plugin](https://marketplace.atlassian.com/plugins/com.atlassian.stash.plugin.stash-web-post-receive-hooks-plugin) The response JSON changed in a backwards incompatible way, since it is now possible to trigger multiple builds rather than just a single one. Note that the GET interface suggested in the UI is still valid. This deprecates the custom Kochiku Stash plugin we have been publishing.

**01/29/2014:**

* The 'auto merge' feature has been renamed internally to merge_on_success which is (hopefully) more descriptive.
* A boolean flag has been added to the repositories table called `allows_kochiku_merges`. This controls whether Kochiku users can request Kochiku to automatically merge their branch if the tests pass (the aforementioned auto merge feature). The setting can be changed on the repositories edit page.