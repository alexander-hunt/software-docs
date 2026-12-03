# Issue Key: PLAT-142

**Issue type:** Delivery

**Summary**

Prevent duplicate Kubernetes rollouts during weekly deployments

**Outcome and value**  
Release operators need a single rollout per deployment request. When Amazon SQS redelivers an event from EventBridge, the deployment worker can start a second rollout and make it unclear which run to monitor.

**Scope**  
Update the Python worker to start a rollout only once per deployment request ID and target environment. Verify the change with pytest and a staging rollout on Amazon EKS.

**Done when**  
- A pytest regression test confirms that processing the same request twice starts only one rollout and preserves the original rollout status.
- A second request with a different ID can still start a rollout in the same environment.
- Replaying the same request in staging produces one rollout in EKS, and the worker logs that it skipped the duplicate.

## Example comments

**Comment**  
Updated the Python worker to skip duplicate requests, and the pytest regression tests passed for both repeated and distinct request IDs. Next, I’ll replay the same request in staging and check the rollout and worker logs.

**Comment**  
Replayed the same request in staging and observed one rollout in EKS. The worker logged that it skipped the duplicate, and I’ll check that the original rollout status is still visible.

**Completion update**  
The Python worker now skips duplicate deployment requests, and pytest confirmed that distinct requests still start separate rollouts. In staging, replaying a request produced one rollout, logged the skipped duplicate, and left the original rollout status visible.
