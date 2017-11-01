
## 1. Email release-signoff when a release is available on test channels

### When

* Look in taskgraph graph for task with name `mozilla-release beta final verification`
* Once this task has run successfully, that means:
    1. The release has finished uploading all artifacts to candidates dir
    2. The `beta-cdntest` channel is serving the release
* No email is required for the `release-cdntest` channel because that is not automatic

### How
* Email release-signoff@mozilla.org with a subject-only email
* The subject line will be of the form:

    `[desktop] Firefox RC Release $version updates are available on the beta-cdntest channel now <EOM>`
    
## 2. Push artifacts to releases directory and mirrors

### When

* Wait for sign off from release-signoff email with a topic like: `[desktop] Please push ${version} to ${channel}` 
    * Version is like `46.0 build 3` and channel is like `release-cdntest` or `cdntest` or `mirrors` or `releases`
* Note: If they do not explicitly ask for `release-cdntest` it is okay to assume it is included. Please mention its inclusion in the reply, and ask for explicit channel names next time.

### How

Release candidate releases depend on two taskcluster graphs. Pushing artifacts to releases happens in graph 2 and will start once graph 2 is submitted.
    
To generate and submit graph 2 of the release:
1. Get a taskid from any task in graph 1. This will be used by graph 2 for obtaining the release version, branch, etc.
2. Call releasetasks_graph_gen.py:
```bash
$ ssh `whoami`@buildbot-master85.bb.releng.scl3.mozilla.com  # host we release-runner and you generate/submit new release promotion graphs
$ sudo su - cltbld
$ TASK_TASKID_FROM_GRAPH1={insert a taskid from any task in graph 1}
$ cd /home/cltbld/releasetasks/
$ git pull origin master  # make sure we are up to date. note: make sure this is on master and clean first
$ cd /builds/releaserunner/tools/buildfarm/release/
$ hg pull -u # make sure we are up to date. note: make sure this is on default and clean first
$ source /builds/releaserunner/bin/activate
# call releasetasks_graph_gen.py with --dry-run and sanity check the graph output that would be submitted
$ python releasetasks_graph_gen.py --release-runner-config=../../../release-runner.yml --branch-and-product-config=/home/cltbld/releasetasks/releasetasks/release_configs/prod_mozilla-release_firefox_rc_graph_2.yml --common-task-id=$TASK_TASKID_FROM_GRAPH1 --dry-run
# call releasetasks_graph_gen.py for reals which will submit the graph to Taskcluster
$ python releasetasks_graph_gen.py --release-runner-config=../../../release-runner.yml --branch-and-product-config=/home/cltbld/releasetasks/releasetasks/release_configs/prod_mozilla-release_firefox_rc_graph_2.yml --common-task-id=$TASK_TASKID_FROM_GRAPH1
```

## 3. Obtain sign-offs for changes

### When

After the scheduled change has been created by the "updates" task, and prior to the desired release publish time

### How

Using the Balrog Scheduled Changes UI: <https://aus4-admin.mozilla.org/rules/scheduled_changes>

Further details and examples can be found on the [[Balrog page|Balrog and Scheduled Changes]]

## 4. Publish the release

### When

Wait for email on the balrog-db-changes list that shows the mapping on the live channel being changed to the Release being shipped.

### How

* Go to the task graph and find taskId of `publish release human decision task`
    * Resolve the "publish release human decision" task:
        `taskcluster task complete <taskId>`
* Announce to release-signoff that the release is live
* Schedule an update in Balrog to change the background rate of the rule to 0% the next day.
    * Go to Balrog and "Schedule an Update" for the "Firefox: release" rule that changes
          "backgroundRate" to 0 at 9am Pacific the following day. All other fields should remain the same.
