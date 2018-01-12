# Prepare for Merge Day

## Prepare a gecko version bump for buildbot

1. Make sure you have a fresh copy of [buildbot-configs](https://hg.mozilla.org/build/buildbot-configs/)
```sh
hg clone ssh://hg.mozilla.org/build/buildbot-configs/
```

2. On the merge day bug, create two patches to bump [gecko_versions.json](https://dxr.mozilla.org/build-central/source/buildbot-configs/mozilla/gecko_versions.json). Get them reviewed but **don't land them yet**. Note that reviewboard can't land on buildbot-configs, you will need to push changes manually.
   * patch 1: bump the version for **mozilla-release, and beta** but NOT mozilla-central. It will serve Firefox's release candidate. [Example](https://bugzilla.mozilla.org/page.cgi?id=splinter.html&bug=1412962&attachment=8941700).
   * patch 2: bump any remaining branches. This includes mozilla-central and comm-central branches. [Example](https://bugzilla.mozilla.org/page.cgi?id=splinter.html&bug=1412962&attachment=8941705).

## Trial Runs

### mozilla-beta => mozilla-release

1. Do a no-op trial run of the mozilla-beta => mozilla-release migration:
```sh
mkdir -p merge_day
cd merge_day
wget https://hg.mozilla.org/build/tools/raw-file/default/buildfarm/utils/archiver_client.py
python archiver_client.py mozharness --destination mozharness-central --repo mozilla-central --rev default --debug  # Central must be used against every branch
python mozharness-central/scripts/merge_day/gecko_migration.py -c merge_day/beta_to_release.py
if [ $? != 0 ]; then echo FAILED; else echo SUCCESSFUL; fi

 ```

2. Check that the exit status from the mozharness command was successful or not, a failure could have occurred here. You can also look at the end of `logs/beta_to_release_raw.log` if necessary.
   * If this step fails, we need to write a patch prior to merge day, and it lands on mozilla-central

3. The script should have created changes, and we can make a diff:
```sh
hg -R build/mozilla-release diff

```

### mozilla-central => mozilla-beta

1. Reuse the merge_day folder from the prior trial run
```sh
cd merge_day

```

2. Do a no-op trial run of the mozilla-central => mozilla-beta migration:
```sh
python mozharness-central/scripts/merge_day/gecko_migration.py -c merge_day/central_to_beta.py
if [ $? != 0 ]; then echo FAILED; else echo SUCCESSFUL; fi

 ```

2. Check that the exit status from the mozharness command was successful or not, a failure could have occurred here. You can also look at the end of `logs/beta_to_release_raw.log` if necessary.
   * If this step fails, we need to write a patch prior to merge day, and it lands on mozilla-central

3. The script should have created changes, and we can make a diff:
```sh
hg -R build/mozilla-beta diff

```
