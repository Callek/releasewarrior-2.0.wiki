# Mergeduty

## Background

Most code changes to Firefox and Fennec land in the [mozilla-central](https://hg.mozilla.org/mozilla-central) repository, and 'nightly' releases are built from that repo. 
DevEdition, Beta and Release Candidate releases are built from the [mozilla-beta](https://hg.mozilla.org/releases/mozilla-beta/) repository, Extended Support Releases from the relevant ESR repo, such as [mozilla-esr52](https://hg.mozilla.org/releases/mozilla-esr52/), and main releases are created from [mozilla-release](https://hg.mozilla.org/releases/mozilla-release/).

How are those repositories kept in sync? That's MergeDuty. You will be merging repositories to create new beta, release candidates, releases and extended support releases.

## Timeline

MergeDuty consists of multiple seperate days of work. Each day you must perform several sequential tasks. The days are spread out over nearly 3 weeks of work.

The process usually operates like this:
* Few days before the merge, do the Prep work, reviews, etc.
* mozilla-beta merges to mozilla-release
* mozilla-esr('s) get version bumped
* mozilla-central merges to mozilla-beta
* Devedition build GTB
* mozilla-central merges to mozilla-beta for the last time
* Firefox Beta GTB

## Resources for performing the merge

1. (optional) A [[dedicated AWS instance|AWS Merge Instance]].

### For locally doing merges

1. ensure your `~/.hgrc` includes:
```ini
[extensions]
transplant=
mq=
rebase=
graphlog=
```
2. Have your computer wired to a stable Internet connection (several gecko clones and huge pushes are planned).
3. File a merge day bug, if it's not done already. [Example](https://bugzilla.mozilla.org/show_bug.cgi?id=1123369).
4. You'll need several GB free, estimate this to be about 30GB (or less).
