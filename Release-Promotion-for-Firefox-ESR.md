
## 1. Email release-signoff when a release is available on test channels

### When
    
* The `esr-localtest` channel serves updates from the candidates directory. 
* No email is required for the `esr-cdntest` channel as it depends on a human decision in automation.
* Look in taskgraph graph for the task named `firefox mozilla-esr push to releases human decision task`
* This and the post-release human task should be the only tasks left blocking the graph
* All other en-us, l10n, partial, and partner artifact generating tasks should be finished.

### How
* Email release-signoff@mozilla.org with a subject-only email
* The subject line will be of the form:

    `[desktop] Firefox ESR $version updates are available on the esr-localtest channel now <EOM>`
    
## 2. Push artifacts to releases directory and mirrors

### When

* Wait for sign off from release-signoff email with a topic like: `[desktop] Please push ${version} to ${channel}` 
    * Version is like `38.0esr` or `38.2.0esr` and the channel is like `esr-cdntest` or `cdntest` or `mirrors` or `releases`
* Note: If they do not explicitly ask for `esr-cdntest` it is okay to assume it is included. Please mention its inclusion in the reply, and ask for explicit channel names next time.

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
$ python releasetasks_graph_gen.py --release-runner-config=../../../release-runner.yml --branch-and-product-config=/home/cltbld/releasetasks/releasetasks/release_configs/prod_mozilla-esr52_firefox_rc_graph_2.yml --common-task-id=$TASK_TASKID_FROM_GRAPH1 --dry-run
# call releasetasks_graph_gen.py for reals which will submit the graph to Taskcluster
$ python releasetasks_graph_gen.py --release-runner-config=../../../release-runner.yml --branch-and-product-config=/home/cltbld/releasetasks/releasetasks/release_configs/prod_mozilla-esr52_firefox_rc_graph_2.yml --common-task-id=$TASK_TASKID_FROM_GRAPH1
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

* Depending on timing you may have one or two graphs. Go to the latest one and find the taskId of `publish release human decision task`
* Resolve the "publish release human decision" task:
    `taskcluster task complete <taskId>`
* Announce to release-signoff that the release is live
