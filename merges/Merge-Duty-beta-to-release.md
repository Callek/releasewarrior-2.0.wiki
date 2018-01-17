# Beta to Release Merge Day

## Buildbot Reconfigs

1. Look at the merge day bug and see if patches need to land at this stage.
2. Land "patch 1" (the mozilla-release/mozilla-beta version bump) to `default` branch, wait for tests to run and confirm they pass in `#releng`
3. In buildbot-configs merge the default branch to the production branch and push.
  *. The reconfiguration is triggered by a cron job every hour exactly on the hour (`0 * * * *` in crontab). Your options are:
    * Wait for the reconfig to happen via cron.
    * Ask buildduty to manually trigger it.
    * Run it yourself, see [<APPENDIX-TODO>](#appendix-perform-a-manual-reconfig) for instructions
4. Wait for the go-to-merge email in release-drivers

## Merge beta to release

1. [Close mozilla-beta](https://mozilla-releng.net/treestatus/show/mozilla-beta). Check "Remember this change to undo later". Please enter a good message as the reason for the closure, such as "Mergeduty - closing beta for VERSION RC week"
2. [Close mozilla-release](https://mozilla-releng.net/treestatus/show/mozilla-release). Check "Remember this change to undo later". Please enter a good message as the reason for the closure, such as "Mergeduty - closing release for VERSION RC week"
3. Run the [no-op trial run](Merge-Duty-Prep#mozilla-beta--mozilla-release) one more time, and show the diff to your co-releaseduty.
4. The diff for `release` should be fairly similar to [this](https://hg.mozilla.org/releases/mozilla-release/rev/70e32e6bf15e), with updated branding as well as the version change.
5. Push your changes:
```sh
python mozharness-central/scripts/merge_day/gecko_migration.py \
  -c selfserve/production.py -c merge_day/beta_to_release.py \
  --create-virtualenv --commit-changes
python mozharness-central/scripts/merge_day/gecko_migration.py \
  -c selfserve/production.py -c merge_day/beta_to_release.py \
  --create-virtualenv --push
```
:warning: If an issue comes up during this phase, you may not be able to ran this command (or the no-op one) correctly. You may need to publicly backout some tags/changesets to get back in a known state.

6. Upon pushing, `beta` should get a `tag` like [this](https://hg.mozilla.org/releases/mozilla-beta/rev/907a3a5c6fed)
7. Verify changesets are visible on release in the [hg pushlog](https://hg.mozilla.org/releases/mozilla-release/pushloghtml) and [Treeherder]( https://treeherder.mozilla.org/#/jobs?repo=mozilla-release). It may take a couple of minutes to appear.
8. Verify the tagging has been pushed to beta in the [hg pushlog](https://hg.mozilla.org/releases/mozilla-beta/pushloghtml) and [Treeherder]( https://treeherder.mozilla.org/#/jobs?repo=mozilla-beta). It may take a couple of minutes to appear.
2. [restore treestatus of mozilla-release](https://mozilla-releng.net/treestatus/show/mozilla-release).


### Bump ESR version

Note: you may have 1 or 2 ESRs to bump.

1. Steps are similar to a merge:
```sh
# go to merge_day directory, created on day 1
ESR_VERSION=52
python mozharness-central/scripts/merge_day/gecko_migration.py -c merge_day/bump_esr.py
hg -R build/mozilla-esr$ESR_VERSION diff
python mozharness-central/scripts/merge_day/gecko_migration.py -c merge_day/bump_esr.py \
  --commit-changes --push
```
2. Verify new changesets popped on https://hg.mozilla.org/releases/mozilla-esr`$ESR_VERSION`/pushloghtml

### It's done!

1. Reply to the migration request with the template:

```
This is now complete:
* mozilla-beta is merged to mozilla-release, new version is XX.Y
* esr is now XX.Y.Z
* beta will stay closed
```