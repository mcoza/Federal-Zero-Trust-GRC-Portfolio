# Risk scoring

Initial score = likelihood × impact (1–5). Scores reflect scenario conditions and existing safeguards as of 2026-08-25, not inherent risk with no controls. This prioritization model is not statistical or FIPS 199 categorization.

## Likelihood

| Score | Likelihood | How I use it |
|---:|---|---|
| 1 | Rare | Unlikely under normal conditions |
| 2 | Unlikely | Possible, but not expected |
| 3 | Possible | Could happen in some circumstances |
| 4 | Likely | Has a reasonable chance of happening |
| 5 | Almost Certain | Expected to happen frequently or repeatedly |

## Impact

| Score | Impact | How I use it |
|---:|---|---|
| 1 | Minimal | Limited operational, security, or compliance effect |
| 2 | Minor | Some disruption or a relatively small control weakness |
| 3 | Moderate | Noticeable operational, security, or compliance impact |
| 4 | Major | Significant access, operational, recovery, or compliance impact |
| 5 | Severe | Serious unauthorized access, data exposure, mission disruption, or audit failure risk |

## Ratings

| Score range | Rating |
|---|---|
| 1-8 | Low |
| 9-14 | Moderate |
| 15-25 | High |

These rating bands are defined for this project. They are not NIST-required thresholds. I use them consistently so the five risks can be compared the same way.

## Rationale and residual risk

Evaluate the threat path, weakness, existing safeguards and potential confidentiality, integrity, availability and mission impact. R-005 impact 4 assumes an administrative workload and one-business-day outage tolerance.

Reassess only when treatment evidence supports a change. PAY-01 restore on 2026-11-12 supports a provisional R-005 estimate of likelihood 2 × impact 4 = 8 (Low), limited to payroll recovery. Broader recovery remains unverified; all risks remain open, other estimates undetermined and no formal acceptance recorded. See [register](risk-register.csv).
