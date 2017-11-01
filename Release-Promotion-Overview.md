

# Requirements

* All steps followed in the [ReleaseDuty Day 1 Checklist](https://github.com/srfraser/releasewarrior-2.0/wiki/ReleaseDuty-Day-1-Checklist-and-FAQ)
* Ability to run the `release` command and find the task group inspector URLs for releases in flight.

# Actions for Desktop related releases

## Summary

1. Email release-signoff when a release is available on test channels
2. Push artifacts to releases directory and mirrors
3. Obtain sign-offs for changes
4. Publish the release
5. Post-release steps

Instructions vary slightly depending on the type of release. More information is on the individual pages:
* [[Firefox Release Instructions|Release Promotion for Firefox Releases]]
* [[Firefox Release Candidate Instructions|Release Promotion for Firefox Release Candidates]]
* [[Firefox Beta Instructions|Release Promotion for Firefox Beta]]
* [[Firefox ESR Instructions|Release Promotion for Firefox ESR]]


## Notes and Background

* `-cdntest` and `-localtest` channels serve releases from the releases directory (mirrors or CDN) or candidates directory depending on the release and channel. They are testing channels used before we serve from the _real_ update channel, but they use the _actual files_ that will be served once a release is published.
* We should notify release-signoff once updates are available on the ${branch}-{cdntest,localtest} channel because we don't have taskcluster email notifications yet.
