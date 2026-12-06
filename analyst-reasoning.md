# Analyst reasoning

Portfolio decision notes for FAS-01, based on synthetic records through November 30, 2026.

**Problem to solve:** Give the System Owner and Authorizing Official a defensible view of security risk, not just a list of controls or completed tasks. These notes explain the reasoning modeled in the case study; the linked artifacts contain the underlying evidence and procedures.

## 1. Establish the mission before selecting controls

Payroll and personnel records create serious confidentiality, integrity and availability consequences. The assumed administrative mission supports a proposed Moderate categorization. Selecting controls solely from the five risks would miss baseline obligations. Shared identity, SIEM and physical-security services may provide common or hybrid controls, but inheritance requires verification. A different mission or dependency could change categorization.

See [Categorization](01-context-and-governance/system-categorization.md) and [Baseline](02-risk-and-controls/baseline-selection.md).

## 2. Prioritize risk, not the number of findings

Access misuse, privileged compromise and lateral movement score 20 because their reach and consequences are broad. Recovery scores 12 under the assumed outage tolerance; availability is not inherently less important. The 5×5 scores guide treatment, not statistical probability or FIPS 199 categorization.

See [Risk register](02-risk-and-controls/risk-register.csv) and [Scoring](02-risk-and-controls/risk-scoring.md).

## 3. Match evidence to the question

Compare approved roles, roster and actual permissions rather than trusting a single worksheet. For privileged access, A-103's password-only login confirms an MFA bypass; missing approval evidence does not prove approval never occurred. Similarly, a signed SOC review cannot compensate for a disabled endpoint collector; the absent admin-source record is separately insufficient evidence.

See [Access workpaper](03-assessment-and-evidence/access-review-workpaper.md), [Domain assessments](03-assessment-and-evidence/domain-assessments.md), and [Source evidence](03-assessment-and-evidence/source-evidence.md).

## 4. Validate technical findings before prescribing a fix

FW-02 violates the approved traffic matrix even though default deny exists. A proposed change is not proof of enforcement; require an approved correction, updated rules and connectivity validation. T-03's old banner is outweighed by authenticated inventory and patch evidence for the fictional advisory. T-01 corroborates an existing finding rather than creating duplicate corrective work.

See [Network and technical workpapers](03-assessment-and-evidence/domain-assessments.md) and [POA&M](04-remediation-and-validation/remediation-tracker.csv).

## 5. Separate correction from continuing risk

Backup success is not recovery proof. PAY-01 met the scenario's 8h RTO and 24h RPO and passed integrity validation; this supports scoped closure and a provisional lower likelihood, not reliable recovery of every system. One successful sample alone is weak evidence for a broader risk reduction. The access and logging closures likewise leave recurring effectiveness unproven.

See [Validation](04-remediation-and-validation/remediation-validation.md) and [Risk summary](02-risk-and-controls/risk-summary.md).

## 6. Recommend a decision supported by current evidence

Three corrective actions remain overdue, and November access/logging evidence is missing. Escalate the MFA bypass, unauthorized flow and gateway flaw; obtain approved schedules and retests. The limited baseline, unverified inheritance and outstanding findings do not support formal authorization readiness. The AO—not the analyst—makes that decision.

See [SAR](05-authorization/assessment-report.md), [Monitoring](06-continuous-monitoring/monitoring.md), and [RACI](01-context-and-governance/responsibility-matrix.md).
