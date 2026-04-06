# Business Spec Quality Telemetry
# Location: /specs/spec-quality-agent/

---
Name: business-spec-quality-telemetry.md
Author: Ash McCarty
Authored Date: 2026-03-07
Revision: v1.1
---

# 1. Purpose

This document defines the telemetry fields captured by the **Business Spec Quality Agent** for each evaluation run.

Telemetry enables:

- specification quality trend analysis
- identification of recurring specification weaknesses
- measurement of organizational maturity over time
- governance visibility into specification readiness
- future correlation with downstream engineering outcomes

Telemetry is **not used for scoring** and must not influence deterministic evaluation.

Telemetry is a **record of the evaluation results**, not a source of evaluation rules.

---

# 2. Telemetry Output Artifact

For every specification evaluation run, the agent must generate a telemetry artifact.

Output location:

`/specs/business-spec-quality-reports/<YYYY-MM-DD>/<SPEC_BASENAME>-quality-telemetry.json`

The telemetry artifact must be generated as part of the **same evaluation run** as the Specification Quality Report.

Telemetry must reflect the **same deterministic scoring outputs** used in the report.

If report generation fails, telemetry must not be treated as a valid completed evaluation artifact.

---

# 3. Telemetry Model Overview

Telemetry is organized into three categories:

1. Run-Level Telemetry
2. Component-Level Telemetry
3. Deduction Telemetry

These categories enable analysis at different levels of detail.

---

# 4. Run-Level Telemetry

Run-level telemetry describes the overall evaluation.

### Required Fields

| Field | Description |
|------|-------------|
| run_id | Unique identifier for the evaluation run |
| report_created_date | Date the quality report was generated |
| specification_name | Name of the evaluated specification |
| spec_path | Path to the evaluated specification |
| owner_full_name | Specification owner |
| product_target | Product or platform the spec applies to |
| primary_domain | Domain classification (Upgrade, Security, Hardware, etc.) |
| spec_version | Version identifier from the specification |
| final_score | Final specification score |
| base_weighted_score | Score before deductions |
| total_deductions | Total points deducted |
| status | Approved or Not Approved |
| status_indicator | 🟢 or 🔴 |
| not_approved_reason_codes | Array of machine-readable reason codes explaining why the specification is Not Approved |
| na_count | Number of components marked N/A |
| top_impact_components | Ordered list of the highest impact deficiencies from the evaluation |
| report_path | Path to the generated quality report |
| telemetry_path | Path to the generated telemetry artifact |
| agent_version | Version of the quality agent |
| framework_version | Version of the framework used |
| scoring_version | Version of the scoring model used |
| output_contract_version | Version of the output contract used |
| telemetry_version | Version of the telemetry model used |

### Notes

- `not_approved_reason_codes` should be empty if the specification is Approved.
- `top_impact_components` should align to the ordered list used in the report output.
- `run_id` must be unique per evaluation run.

---

# 5. Component-Level Telemetry

Component-level telemetry records scoring outcomes for each specification component.

This enables analysis of recurring weaknesses across the organization.

### Required Fields Per Component

| Field | Description |
|------|-------------|
| component_name | Name of the specification component |
| score | Component score (0-5) |
| applied_status | Yes, No, or N/A |
| was_missing | True if the component was missing |
| invalid_na | True if N/A was declared but invalid |
| is_top_impact | True if the component appears in the highest impact deficiencies list |

All 20 components must appear in telemetry regardless of score.

### Notes

- `applied_status` must align with the report output.
- `is_top_impact` supports future reporting and trend analysis.

---

# 6. Deduction Telemetry

Deduction telemetry captures global penalties applied during scoring.

### Fields

| Field | Description |
|------|-------------|
| implementation_leakage_penalty_points | Points deducted for implementation detail |
| structural_penalty_points | Points deducted for structural formatting issues |
| invalid_na_penalty_points | Points deducted for invalid N/A usage |
| deduction_count | Total number of deductions applied |

---

# 7. Not Approved Reason Codes

Reason codes provide a machine-readable explanation for why a specification was marked **Not Approved**.

These codes support trend analysis, dashboarding, and future governance reporting.

### Allowed Reason Codes

- `LOW_TOTAL_SCORE`
- `ACCEPTANCE_CRITERIA_BELOW_THRESHOLD`
- `PROBLEM_STATEMENT_BELOW_THRESHOLD`
- `BUSINESS_VALUE_BELOW_THRESHOLD`
- `CUSTOMER_VALUE_BELOW_THRESHOLD`
- `INVALID_NA_USAGE`
- `IMPLEMENTATION_LEAKAGE`
- `STRUCTURAL_DEFICIENCY`

### Rules

- A specification may include multiple reason codes.
- Reason codes must reflect deterministic scoring outcomes only.
- Reason codes must not be derived from non-deterministic advisory guidance.

---

# 8. Example Telemetry Output

Example JSON structure:

```json
{
  "run_id": "bqa-2026-03-07-001",
  "report_created_date": "2026-03-07",
  "specification_name": "business-spec.md",
  "spec_path": "/specs/business-spec.md",
  "owner_full_name": "Ash McCarty",
  "product_target": "DPC",
  "primary_domain": "Serviceability",
  "spec_version": "v1.0",
  "final_score": 78,
  "base_weighted_score": 84,
  "total_deductions": 6,
  "status": "Not Approved",
  "status_indicator": "🔴",
  "not_approved_reason_codes": [
    "LOW_TOTAL_SCORE",
    "ACCEPTANCE_CRITERIA_BELOW_THRESHOLD"
  ],
  "na_count": 2,
  "top_impact_components": [
    "Acceptance Criteria",
    "Business Value",
    "Dependencies"
  ],
  "report_path": "/specs/business-spec-quality-reports/2026-03-07/business-spec-quality-report.md",
  "telemetry_path": "/specs/business-spec-quality-reports/2026-03-07/business-spec-quality-telemetry.json",
  "agent_version": "v1.2",
  "framework_version": "v1.0",
  "scoring_version": "v1.0",
  "output_contract_version": "v1.1",
  "telemetry_version": "v1.1",
  "components": [
    {
      "component_name": "Acceptance Criteria",
      "score": 2,
      "applied_status": "Yes",
      "was_missing": false,
      "invalid_na": false,
      "is_top_impact": true
    },
    {
      "component_name": "Telemetry",
      "score": 0,
      "applied_status": "No",
      "was_missing": true,
      "invalid_na": false,
      "is_top_impact": false
    }
  ],
  "deductions": {
    "implementation_leakage_penalty_points": 3,
    "structural_penalty_points": 0,
    "invalid_na_penalty_points": 3,
    "deduction_count": 2
  }
}