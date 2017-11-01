
## 1. Email release-signoff when a release is available on test channels

### When

* The `release-localtest` channel serves updates from the candidates directory. 
* No email should be sent for the `release-cdntest` channel as it depends on a human decision in automation
    
* Look in the taskgraph for the task named `firefox mozilla-release push to releases human decision task`.
* This and the post-release human task should be the only tasks left blocking the graph
* All other en-us, l10n, partial, and partner artifact generating tasks should be finished. 
    * However, in emergency situations, the partner artifacts should not block sending out the email, provided the `firefox mozilla-release checksums builder` task completed successfully.

### How
* Email release-signoff@mozilla.org with a subject-only email
* The subject line will be of the form:

    `[desktop] Firefox Release $version updates are available on the release-localtest channel now <EOM>`
    
## 2. Push artifacts to releases directory and mirrors

### When

* Wait for sign off from the release-signoff mailing list with a topic like: `[desktop] Please push ${version} to ${channel}` 
    * Version is like `46.0 build 3` and channel is like `release-cdntest` or `cdntest` or `mirrors`
* Note: If they do not explicitly ask for `release-cdntest` it is okay to assume it is included. Please mention its inclusion in the reply, and ask for explicit channel names next time.

### How

* Get the taskid from the task named `firefox mozilla-release push to releases human decision task` in the task graph
* This task is blocking `[beetmover] firefox mozilla-release push to releases`
* To resolve the human decision task run the following:
```bash
 taskcluster task complete $TASK_ID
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
