# Remediation Process

## How I use the tracker

The remediation tracker turns an issue into work with an owner, target date, closure requirements, and evidence.

For each item, I want to know what the problem is, which risk and controls it ties back to, who owns the fix, what has to happen before closure, and what evidence supports the closure decision.

## Ownership

The ownership labels in this repo refer to different levels of responsibility:

- **Risk Owner:** the System Owner for the five system-level risks in this scenario.
- **Risk Action Owner:** the technical team responsible for carrying out the selected risk treatment.
- **Remediation Owner:** the team assigned to a specific POA&M corrective action.
- **System Security Officer (SSO):** coordinates the risk register, evidence, and POA&M tracking.
- **Control Assessor:** owns assessment conclusions and remediation validation when a retest or formal assessment is required.
- **Authorizing Official (AO):** makes formal authorization and system-level risk acceptance decisions. The AO does not perform day-to-day remediation.

The detailed responsibility split is documented in the [Responsibility Matrix](../01-context-and-governance/responsibility-matrix.md).

## Source matters

The `Source` field separates tested findings from conditions that are part of the scenario baseline.

- **Assessment finding:** came from a completed control review.
- **Scenario baseline:** an assumed starting condition in the fictional environment that has not been tested yet.

That distinction keeps the tracker from implying that every open item came from a completed assessment.

The `Controls` field shows which controls connect to the issue. It does not mean those controls were assessed.

The `Initial risk rating` field carries the current rating from the related risk register entry. It is not a separate severity score for the remediation item.

## The flow

| Step | What happens |
|---:|---|
| 1 | Identify the issue or assessment finding |
| 2 | Tie it to the related risk and controls |
| 3 | Define the corrective action |
| 4 | Assign a remediation owner |
| 5 | Set milestones and a target date |
| 6 | Define what must be true before the item can close |
| 7 | Collect and review evidence or retest the condition |
| 8 | Close the item when the requirements are met and supported by evidence |

## Closure requirements and evidence

`Closure requirements` describes what has to be true before an item can close.

`Closure evidence` lists the evidence that actually supports a closed item. Open items leave this field blank because the evidence has not been produced or validated yet.

That keeps planned work separate from completed work.

## Statuses

| Status | Meaning |
|---|---|
| Open | Work has not started or is waiting for action |
| In Progress | Work has started, but the item is not ready for validation |
| Pending Validation | The fix is complete and waiting for evidence review or retest |
| Closed | The closure requirements were met and supported by evidence |

## Dates

I use specific dates instead of vague 30-day or 60-day placeholders. The dates belong to this scenario and are not universal federal deadlines.

## What counts as closed

An item is not closed just because the owner says it is fixed.

```text
Fix completed
→ closure requirements met
→ evidence reviewed or retest performed
→ condition verified
→ closure evidence retained
→ item closed
```

Closure applies to the issue being tracked. It does not automatically close the larger risk or establish an acceptable residual risk.


## Operational reporting

As-of date 2026-11-30. Preserve original target dates, milestone dates, actual closure and approved revised date. Open items past target are overdue; request owner explanation, approved revised schedule and escalate to SSO/System Owner. Proposed changes are not approved. Original scenario conditions were refined by assessments; see [SAR](../05-authorization/assessment-report.md). Empty closure evidence on open items does not mean no assessment evidence.

The first five items were opened as baseline concerns on 2026-08-25; the Source field now points to the later workpaper that refined or confirmed each concern. F-005 initially represented insufficient evidence, not a proven backup failure. A baseline concern is not a confirmed finding merely because it has a tracking ID. Milestones correspond in order to the three actions in the corrective plan; dates are targets, not completion claims.
