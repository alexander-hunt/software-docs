# Jira Kanban delivery example

*Simulated delivery ticket; the issue key, comments, and results are illustrative.*

## Issue key: PLAT-142

### Summary

Prevent duplicate Kubernetes rollouts during weekly deployments

### Outcome and value

Release operators should have only one Kubernetes rollout to monitor per deployment request and target environment, even when Amazon SQS redelivers an event.

### Scope

Update the Python worker to start a rollout only once per deployment request ID and target environment. Verify the change with pytest and a staging rollout on Amazon EKS.

### Done when

- Pytest confirms that a duplicate request in the same environment starts only one rollout and preserves the original rollout status.
- Pytest confirms that a different request ID in the same environment or the same ID in a different environment can still start a rollout.
- Replaying the same request in staging produces one rollout in EKS, and the worker logs that it skipped the duplicate.

## Updates

### Progress comment

Updated the worker, and the pytest regression tests passed for duplicate requests, different request IDs, and different target environments. Next, I'll replay a request in staging and check the rollout and worker logs.

### Progress comment

Replaying the request in staging produced one EKS rollout, and the worker logged that it skipped the duplicate. I'll check that the original rollout status is still visible.

### Completion update

The worker now skips duplicate requests, and pytest confirmed that distinct request IDs and target environments can still start separate rollouts. In staging, replaying a request produced one rollout, logged the skipped duplicate, and left the original rollout status visible.
