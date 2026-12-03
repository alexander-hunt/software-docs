# Example Jira Kanban tickets

These fictional tickets show how to write and close platform engineering work.

## Stabilize Spring Boot rollouts on EKS

**Summary**

Keep Spring Boot pods out of service traffic until they are ready.

**Outcome and value**

During rolling updates, requests can reach new pods before the application is ready to serve them. Platform operators need rollouts that keep requests flowing while new pods start.

**Scope**

Update the service's Helm chart to point the Kubernetes readiness probe at the Spring Boot Actuator readiness endpoint. Verify the change with a rolling update in staging.

**Done when**

- The rendered Helm chart configures the readiness probe for the Actuator readiness endpoint.
- In staging, new pods stay out of Service traffic until the readiness probe passes.
- Test requests through the Service succeed throughout the staging rollout.

**Completion update**

Updated the Helm chart and ran a rolling update in staging. The EndpointSlice showed new pods becoming ready only after the probe passed. Test requests succeeded throughout the rollout.

## Prevent duplicate deployment runs from retried events

**Summary**

Create a single deployment run when SQS redelivers a request.

**Outcome and value**

A retried event can start a second rollout for the same request. Platform operators need a single deployment run per request so they can track its status and retry it safely.

**Scope**

Update the Python Lambda that consumes deployment events routed from EventBridge to SQS. Use the deployment request ID to create the run record only if it does not already exist. The deployment orchestrator uses this record to pick up queued runs.

**Done when**

- Automated pytest coverage shows that concurrent deliveries of the same request create one queued run record.
- In staging, a retry after a simulated failure before the record is saved creates the run. A retry after the record is saved preserves the existing run and its status.
- CloudWatch logs let an operator trace the original event and the retry by deployment request ID.

**Completion update**

Added request-ID deduplication to the Python Lambda. The pytest suite passed the concurrent delivery case. Staging retries before and after the record was saved produced one run per request and preserved its status on redelivery. CloudWatch logs showed both attempts under the same request ID.
