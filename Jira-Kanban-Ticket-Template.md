# Jira Kanban ticket template

Paste the summary and description into the corresponding Jira fields. Replace the bracketed prompts and remove sections that do not apply. The template works for delivery, operational work, and investigations. For an investigation, name the decision or finding it will produce.

## Copy into Jira

**Summary**

[Action verb + concrete outcome, deliverable, or decision]

**Description**

**Outcome and value**  
[What will change, who benefits, and why it matters. State the expected benefit in one or two sentences.]

**Scope**  
[What this ticket will deliver or decide. Link related issues or supporting material if useful.]

**Done when**  
- [An observable result or decision is in place.]
- [A check, artifact, or sign-off verifies it, if applicable.]

**Blocker or dependency (if any)**  
[What is needed, who can help, and the next action. Include the Jira key if there is a related issue.]

**Completion update (fill in when closing)**  
[What you actually delivered or decided, how you verified it, and any observed impact. Link the evidence if available.]

## Example

**Summary**

Restore reliable data in the weekly finance export

**Outcome and value**  
Finance needs current data in the weekly export to complete reconciliation.

**Scope**  
Fix the stale-data issue in the existing export and verify the generated file against the source.

**Done when**  
- The export reflects the reporting period selected.
- Finance confirms it can use the file for reconciliation.

**Completion update**  
Corrected the export's reporting-period filter, generated a new file, and matched its totals to the source. Finance confirmed the file was usable for reconciliation.

## Use it on your Kanban board

- Give each ticket one outcome, deliverable, or decision. Capture the steps and progress in that ticket. Split work when a result can be delivered or verified independently.
- Use your team's Jira statuses and work-in-progress limits. Keep status current on the board and record meaningful progress in comments.
- If work is blocked, use Jira's flag where available and record what will unblock it.
- Close when the ticket meets its stated criteria. Record what happened and distinguish observed impact from the benefit you expected.

## References

- [The Kanban Guide, May 2025](https://kanbanguides.org/the-kanban-guide/2025.5/pdf/kanban-guide.v2025.5.en.pdf)
- [Atlassian's Kanban tutorial for Jira](https://www.atlassian.com/agile/tutorials/how-to-do-kanban-with-jira)
- [Atlassian Support on flagging a work item](https://support.atlassian.com/jira-software-cloud/docs/flag-an-issue/)
