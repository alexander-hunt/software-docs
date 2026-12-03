# Issue Key: OPS-142

**Summary**

Restore reliable data in the weekly finance export

**Outcome and value**  
Finance needs current data in the weekly export to complete reconciliation.

**Scope**  
Fix the stale-data issue in the existing export and verify the generated file against the source.

**Done when**  
- The export reflects the reporting period selected.
- Finance confirms it can use the file for reconciliation.

## Example comments

**Comment**  
Corrected the reporting-period filter that caused the export to show stale data. Next, I’ll regenerate the file and verify its totals against the source.

**Comment**  
Regenerated the export for the selected period and confirmed its totals match the source. Finance still needs to confirm it can use the file for reconciliation.

**Completion update**  
Corrected the export's reporting-period filter, generated a new file, and matched its totals to the source. Finance confirmed the file was usable for reconciliation.
