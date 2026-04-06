# Business Spec Quality Scoring
# Location: /specs/spec-quality-agent/

---
Name: business-spec-quality-scoring.md
Author: Ash McCarty
Authored Date: 2026-03-07
Revision: v1.0

---
# 1. Purpose

This document defines the **authoritative scoring model** for the Business Spec Quality Agent.

It exists to translate the quality standards defined in the framework into a deterministic scoring methodology that can be applied consistently across business specifications.

This document defines:

- scoring purpose
- scoring inputs
- scoring dimensions
- component scoring scale
- component weighting
- global deductions
- N/A scoring behavior
- final score calculation
- Not Approved conditions
- deterministic scoring requirements
- advisory versus scoring boundaries

This document should be used together with the framework and not as a replacement for it.

---

# 2. Relationship to the Framework

The framework remains the authoritative source of truth for:

- specification component definitions
- mandatory versus conditional components
- what good looks like
- measurable expectations
- anti-patterns
- valid N/A conditions
- governance expectations

This scoring document does **not** redefine those items.

This document defines **how** the framework is converted into a score.

If a conflict exists between this document and the framework, the framework wins for component meaning and evaluation intent. This document wins for scoring calculation, weighting, deductions, and gating.

---

# 3. Scoring Objectives

The scoring model exists to:

- provide a deterministic quality evaluation of business specifications
- establish a repeatable quality gate before the business specification is translated to the engineering technical specification
- reduce ambiguity and rework downstream
- create measurable quality trends across Product Management
- enable organizational telemetry and maturity analysis

The scoring model is intended to evaluate **specification quality**, not feature desirability, roadmap priority, or implementation correctness.

---

# 4. Scoring Boundaries

The scoring model evaluates only what is explicitly present in the business specification.

The scoring model must not:

- infer missing content
- hallucinate rationale, metrics, dependencies, or acceptance criteria
- invent feature intent
- score based on assumptions not present in the specification

If content is absent, it must be treated as missing or invalid according to the framework.

---

# 5. Deterministic Scoring Requirement

Scoring must be deterministic.

For the same specification input and the same scoring configuration, the following must not vary across runs:

- component scores
- weighted score
- deductions
- final score
- approval status
- Not Approved conditions

Deterministic scoring is required for:

- governance
- repeatability
- auditability
- fairness
- telemetry integrity

Advisory rewrite suggestions or coaching guidance may be non-deterministic, but they must not affect scoring outcomes.

---

# 6. Scoring Inputs

The scoring model requires the following inputs:

- the Business Specification markdown file
- the Business Spec Quality Framework
- the component weighting model
- the deduction rules
- the output contract

Optional input:
- high-scoring reference repository

The high-scoring reference repository may inform advisory benchmarking, but it must not override explicit scoring rules.

---

# 7. Scoring Dimensions

Business specifications are evaluated across the following dimensions:

## 7.1 Completeness
- all required components are present
- conditional components are either completed or marked N/A with valid rationale
- measurable expectations are satisfied

## 7.2 Conciseness
- avoids redundancy
- avoids filler
- avoids unnecessary repetition

## 7.3 Clarity
- avoids ambiguity
- avoids vague language
- uses precise and observable terminology

## 7.4 Depth
- provides sufficient detail for downstream consumption
- avoids superficial or placeholder content
- does not drift into engineering implementation detail

## 7.5 Structure
- follows logical organization
- maintains consistent sequencing
- supports human and AI readability

## 7.6 Implementation Discipline
- business specifications must remain focused on Why and What
- engineering implementation detail is penalized

---

# 8. Scoring Architecture

The scoring model operates on three layers:

## Layer 1 - Component Score
Each specification component receives a raw score from 0 to 5.

## Layer 2 - Component Weighting
Each component score is weighted according to its relative importance.

## Layer 3 - Spec Integrity Adjustments
Global deductions are applied after weighted scoring.

These adjustments include:

- implementation leakage penalty
- structural penalty
- invalid N/A handling penalty
- optional metadata penalty if enabled by policy

---

# 9. Component Scoring Scale

Each component must be assigned an integer score from 0 to 5.

- **0** - Missing entirely
- **1** - Present, but severely incomplete or unclear
- **2** - Partially defined with major gaps
- **3** - Adequate with minor gaps
- **4** - Strong, clear, and mostly complete
- **5** - Exemplary, clear, measurable, concise, and well structured

Component scores must be determined using the measurable expectations and anti-patterns defined in the framework.

---

# 10. Component Weighting Model

Not all components are weighted equally.

The following weights apply:

- **Summary**: 2%
- **Problem Statement**: 8%
- **Business Value**: 9%
- **Customer Value**: 9%
- **User Personas**: 5%
- **Use Cases**: 8%
- **Usability**: 2%
- **Reliability**: 2%
- **Supportability**: 5%
- **Security**: 5%
- **Performance**: 2%
- **Telemetry**: 3%
- **APIs**: 2%
- **Documentation**: 4%
- **Dependencies**: 7%
- **Risks**: 4%
- **Opportunity Cost**: 3%
- **Acceptance Criteria**: 15%
- **Feature Scope & Sequencing**: 2%
- **Artifacts**: 3%

These weights must total 100 before any valid N/A normalization is applied.

---

# 11. N/A Scoring Policy

Conditional components may be marked:

- NA
- N/A
- Not Applicable

Only if a valid rationale is provided according to the framework.

## 11.1 Valid N/A Handling

If a component is marked N/A, NA, or Not Applicable with valid rationale:

- exclude the component from the denominator
- re-normalize the remaining component weights so total applied weight remains 100
- track N/A usage as a separate metric
- do not penalize the specification for valid N/A usage

## 11.2 Invalid N/A Handling

If a component is marked N/A without valid rationale:

- treat the component as missing
- assign component score = 0
- apply invalid N/A global penalty
- reflect the issue in the report feedback

## 11.3 Mandatory Components

Mandatory components may not be marked N/A.

If a mandatory component is marked N/A:

- treat as invalid N/A
- assign component score = 0
- apply invalid N/A handling rules

---

# 12. Global Deduction Rules

The following deductions override component-level scoring.

## 12.1 Implementation Leakage Penalty

Apply when the business specification includes How details such as:

- architecture design
- code-level detail
- tool or SDK selection
- implementation sequencing beyond business need
- schema or endpoint detail
- engineering solution design

Deductions:

- **Minor leakage**: subtract 3 points
- **Moderate leakage**: subtract 7 points
- **Heavy leakage**: subtract 12 points

## 12.2 Structural Penalty

Apply when the specification is structurally deficient, including:

- inconsistent formatting
- missing required headings
- major sequencing disorder
- duplicate component sections that reduce parseability

Deductions:

- **Minor formatting issues**: subtract 3 points
- **Major formatting issues or structural disorder**: subtract 7 points

## 12.3 Invalid N/A Penalty

Apply when N/A is used without valid rationale.

Recommended deduction:

- subtract 2 points per invalid N/A usage event

If a different value is later defined in policy configuration, that configuration wins.

## 12.4 Metadata Penalty

Traceability metadata is not part of component scoring.

By default, missing metadata should be highlighted in feedback and not deducted from score unless an explicit metadata penalty policy is enabled.

If enabled, the metadata penalty must be defined in configuration and applied consistently.

---

# 13. Final Score Calculation

The final score must be calculated in the following order:

## 13.1 Score Components
For each component:
- assign a raw score from 0 to 5

## 13.2 Normalize Component Scores
For each component:
- `Normalized Score = Component Score / 5`

## 13.3 Apply Component Weights
For each component:
- `Weighted Component Score = Normalized Score x Component Weight`

## 13.4 Weighted Score Deficit
- `Weighted Score Deficit = Component Weight x (5 - Component Score)`

## 13.4 Sum Weighted Scores
- sum all weighted component scores to create the Base Weighted Score

## 13.5 Apply Valid N/A Normalization
If valid N/A components exist:
- exclude them from the denominator
- re-normalize remaining weights before calculating the Base Weighted Score

## 13.6 Apply Global Deductions
Subtract all applicable global deductions from the Base Weighted Score.

## 13.7 Bound the Final Score
- minimum final score = 0
- maximum final score = 100

---

# 14. Approval and Not Approved Rules

## 14.1 Approval Threshold

A specification is **Approved** if:

- final score is greater than or equal to 80
- no automatic Not Approved condition is triggered

A specification is **Not Approved** if:

- final score is below 80
- or any automatic Not Approved condition is triggered

## 14.2 Automatic Not Approved Conditions

Regardless of total score, a specification must be marked **Not Approved** if any of the following component scores are below 3:

- Acceptance Criteria
- Problem Statement
- Business Value
- Customer Value

---
# 15. Scoring Output Requirements

The scoring model must produce:

- final score
- approval status
- component score breakdown
- applied weights
- deductions applied
- N/A summary
- top impact deficiencies
- detailed deterministic findings

The structure and formatting of the report are governed by the output contract.

This scoring document defines the logic that populates the report, but does not define the report format itself.

# 16. Telemetry Output Requirements

The scoring model must produce deterministic outputs suitable for telemetry generation.

Telemetry must reflect:

- component scores
- applied status
- deductions
- final score
- approval status
- top impact components

Telemetry must not include non-deterministic advisory guidance content.

---

# 17. Deterministic vs Advisory Output Boundary

The following outputs must be deterministic:

- component scores
- final score
- deductions
- approval status
- Not Approved triggers
- top impact components
- citations used to justify deductions

The following outputs may be non-deterministic and LLM-generated:

- rewrite suggestions
- coaching guidance
- stronger phrasing suggestions
- optional improvement examples

Non-deterministic advisory guidance must not alter:

- scores
- deductions
- approval status
- gating outcomes

---

# 18. Optional Reference Model Usage

If a high-scoring reference repository exists, it may be used for advisory benchmarking only.

It may help identify patterns such as:

- unusually short specifications
- excessive verbosity
- missing quantified metrics
- structural deviation from strong examples

The reference model must not introduce subjective penalties beyond the explicit scoring rules defined in this document and the framework.

If the repository is missing or empty, the scoring model must ignore it without penalty.

---

# 19. Governance

This document is the authoritative source of truth for scoring behavior.

