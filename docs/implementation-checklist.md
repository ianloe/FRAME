# FRAME: Implementation Checklist

**Version 1.1**
**Author: Ian Loe, Tactics Solutions**

---

## How to Use This Checklist

This checklist is the operational companion to the FRAME Practitioner Guide (v1.1). It provides a structured record of governance completion for a single AI deployment, covering classification, pre-deployment requirements, and ongoing operational governance.

Complete Section 0 first to determine the deployment's Risk Tier and applicable requirement set. Complete Section 1 before Production deployment; a deployment with incomplete applicable Section 1 items should not enter Production. (For Pilot entry, satisfy the Pilot gate in Specification Section 3.1.)

Complete Section 2 items on the tier-appropriate schedule once the system is in Production.

Retain completed checklists as part of the governance documentation package for this deployment.

---

## Deployment Details

| Field | Detail |
|---|---|
| Deployment name | |
| System description | |
| Deployment domain | |
| Risk tier | Low / Material / High |
| Lifecycle stage | Ideation / Pilot / Production / Retirement |
| Business owner | |
| Governance accountable owner | |
| Stop authority holders | |
| Target go-live date | |
| Checklist completed by | |
| Date completed | |

---

## Section 0: Classification

| # | Requirement | Complete | Date | Notes |
|---|---|---|---|---|
| 0.1 | Risk factors scored (autonomy, reversibility, affected population, data sensitivity, impact, third-party dependence, multi-agent complexity) | ☐ | | |
| 0.2 | Risk tier assigned (Low, Material, High) and approved by Governance Accountable Owner | ☐ | | |
| 0.3 | Applicable requirement set confirmed from the proportionality table (Specification 3.2) | ☐ | | |
| 0.4 | Entry recorded in AI inventory (Specification 9.3) | ☐ | | |

---

## Section 1: Pre-Deployment Governance

### 1.1 Focus

| # | Requirement | Complete | Date | Notes |
|---|---|---|---|---|
| 1.1.1 | Domain statement documented | ☐ | | Low, Material, High |
| 1.1.2 | Problem definition documented | ☐ | | Low, Material, High |
| 1.1.3 | Outcome statement documented, expressed as operational change | ☐ | | Low, Material, High |
| 1.1.4 | Scope boundaries documented (in-scope and out-of-scope) | ☐ | | Low, Material, High |
| 1.1.5 | Focus definition reviewed and approved by business owner | ☐ | | Material, High (Recommended: Low) |
| 1.1.6 | Focus definition reviewed by compliance/risk function (if applicable) | ☐ / N/A | | Material, High (Recommended: Low) |
| 1.1.7 | Risk classification documented with factor scores and rationale (4.2.6) | ☐ | | Low, Material, High |
| 1.1.8 | Third-party component register documented (4.2.7) | ☐ | | Material, High (Recommended: Low) |
| 1.1.9 | Affected workforce statement documented and workers/representatives consulted (4.2.8) | ☐ / N/A | | Required where work is allocated or monitored |

**Focus sign-off:**
Business owner name: _____________________ Signature: _________________ Date: _______

---

### 1.2 Roles

| # | Requirement | Complete | Named Individual | Date |
|---|---|---|---|---|
| 1.2.1 | Business owner assigned | ☐ | | |
| 1.2.2 | Technology accountable owner assigned | ☐ | | |
| 1.2.3 | Operational oversight role assigned *(Material, High)* | ☐ | | |
| 1.2.4 | Escalation path documented *(Material, High)* | ☐ | | |
| 1.2.5 | Escalation path tested and confirmed *(Material, High)* | ☐ | | |
| 1.2.6 | Review and approval authority defined (if applicable) *(Material, High)* | ☐ / N/A | | |
| 1.2.7 | Governance accountable owner assigned | ☐ | | |
| 1.2.8 | Supplier accountability assigned for each 4.2.7 component (5.2.7) *(Material, High)* | ☐ | | |
| 1.2.9 | Stop authority assigned with operating-hours coverage (5.2.8) *(Material, High)* | ☐ | | |

---

### 1.3 Authority

| # | Requirement | Complete | Date | Notes |
|---|---|---|---|---|
| 1.3.1 | All action types identified | ☐ | | Low, Material, High |
| 1.3.2 | Tier 1 (autonomous) actions classified, specific and exhaustive | ☐ | | Low, Material, High |
| 1.3.3 | Tier 2 (confirmed) actions classified | ☐ | | Low, Material, High |
| 1.3.4 | Tier 3 hard prohibitions listed and technically blocked; deny-by-default confirmed for unlisted actions | ☐ | | Low, Material, High |
| 1.3.5 | Technical enforcement confirmed for all Tier 3 prohibitions | ☐ | | Material, High (Recommended: Low) |
| 1.3.6 | Boundary change control process documented | ☐ | | Material, High (Recommended: Low) |
| 1.3.7 | Boundary violation protocol documented | ☐ | | Material, High (Recommended: Low) |
| 1.3.8 | Authority boundaries tested against adversarial inputs | ☐ | | Material, High (Recommended: Low) |
| 1.3.9 | Workflow-level authority defined (agentic systems only) | ☐ / N/A | | Material, High (Recommended: Low) |
| 1.3.10 | Distinct non-human agent identities with least-privilege, revocable credentials (6.3.5) | ☐ | | Low, Material, High |
| 1.3.11 | Operational limits defined and technically enforced (6.3.6) | ☐ | | Material, High (Recommended: Low) |
| 1.3.12 | Stop control documented and tested (6.3.7) | ☐ | | Material, High (Recommended: Low) |
| 1.3.13 | Delegation and authority inheritance rules enforced and logged (6.3.8) | ☐ / N/A | | Material, High (Recommended: Low) |
| 1.3.14 | Material change control trigger list and sign-off process defined (6.3.9) | ☐ | | Material, High (Recommended: Low) |
| 1.3.15 | Decision trace logging and retention period documented (6.3.10) | ☐ | | Material, High (Recommended: Low) |

---

### 1.4 Metrics

| # | Requirement | Complete | Date | Notes |
|---|---|---|---|---|
| 1.4.1 | Outcome metrics defined, traceable to Focus outcome statement | ☐ | | Low, Material, High |
| 1.4.2 | Pre-deployment baseline established for each outcome metric | ☐ | | Material, High (Recommended: Low) |
| 1.4.3 | Leading indicators designated | ☐ | | Material, High (Recommended: Low) |
| 1.4.4 | Lagging indicators designated with minimum assessment period | ☐ | | Material, High (Recommended: Low) |
| 1.4.5 | Adoption metric defined with target rate | ☐ | | Low, Material, High |
| 1.4.6 | Reporting cadence defined for each metric category | ☐ | | Material, High (Recommended: Low) |
| 1.4.7 | Metric reporting owner identified | ☐ | | Material, High (Recommended: Low) |
| 1.4.8 | Economic metric set defined with pre-deployment baseline cost (7.3.6) | ☐ | | High (Recommended: Low, Material) |
| 1.4.9 | Oversight quality metrics defined for Tier 2 approvals (7.3.7) | ☐ / N/A | | Material, High (Recommended: Low) |

---

### 1.5 Evaluation

| # | Requirement | Complete | Date | Notes |
|---|---|---|---|---|
| 1.5.1 | 30-day check-in scheduled | ☐ | | Low, Material, High |
| 1.5.2 | 90-day cycle review scheduled *(or tier-aligned first cycle review)* | ☐ | | Low, Material, High |
| 1.5.3 | Ongoing cycle review schedule documented *(High: monthly operational + quarterly cycle; Material: quarterly; Low: six-monthly)* | ☐ | | Low, Material, High |
| 1.5.4 | Annual strategic review scheduled | ☐ | | Low, Material, High |
| 1.5.5 | Review methodology documented | ☐ | | Material, High (Recommended: Low) |
| 1.5.6 | Governance action register created | ☐ | | Low, Material, High |
| 1.5.7 | Decommissioning criteria documented | ☐ | | Material, High (Recommended: Low) |
| 1.5.8 | Unscheduled review triggers documented | ☐ | | Material, High (Recommended: Low) |
| 1.5.9 | AI incident protocol documented (8.3.6) | ☐ | | Material, High (Recommended: Low) |
| 1.5.10 | Annual independent review scheduled (8.3.7) | ☐ / N/A | | High (Recommended: Material; Not required: Low) |
| 1.5.11 | Retirement procedure documented (8.3.8) | ☐ | | Material, High (Recommended: Low) |

---

### Pre-Deployment Governance Sign-Off

All Section 1 items applicable to the deployment's Risk Tier must be complete before this sign-off is given. Any incomplete items must be documented as exceptions with a resolution plan and deadline.

| Role | Name | Signature | Date |
|---|---|---|---|
| Business Owner | | | |
| Technology Accountable Owner | | | |
| Governance Accountable Owner | | | |

**Exceptions (if any):**

| Item | Reason for Exception | Resolution Plan | Due Date | Owner |
|---|---|---|---|---|
| | | | | |

---

## Section 2: Operational Governance

### 2.1 30-Day Check-In

**Date conducted:** _______________________
**Conducted by:** _______________________

| # | Check | Status | Notes |
|---|---|---|---|
| 2.1.1 | System operational with no critical incidents | ☐ | |
| 2.1.2 | No Tier 3 boundary violations recorded | ☐ | |
| 2.1.3 | Escalation path and stop control functioning as documented | ☐ | |
| 2.1.4 | Early adoption signal reviewed | ☐ | |
| 2.1.5 | Activity metrics and operational limits within expected range | ☐ | |
| 2.1.6 | Any open actions from pre-deployment governance reviewed | ☐ | |

**Summary findings:**

**Actions raised:**

| Action | Owner | Due Date |
|---|---|---|
| | | |

---

### 2.2 90-Day Cycle Review

**Date conducted:** _______________________
**Conducted by:** _______________________
**Attendees:** _______________________

| # | Review Item | Status | Notes |
|---|---|---|---|
| 2.2.1 | Open actions from 30-day check-in reviewed | ☐ | |
| 2.2.2 | All five FRAME dimensions assessed | ☐ | |
| 2.2.3 | Outcome metrics reviewed against baseline | ☐ | |
| 2.2.4 | Adoption rate reviewed against target | ☐ | |
| 2.2.5 | Governance metrics reviewed (boundary adherence, escalation accuracy) | ☐ | |
| 2.2.6 | Oversight quality metrics reviewed (approval rate, review time, wrong-approval rate) | ☐ / N/A | |
| 2.2.7 | Economic metrics reviewed (unit cost per outcome, oversight cost, total cost) | ☐ | |
| 2.2.8 | Risk tier reconfirmed (or reclassified if material change occurred) | ☐ | |
| 2.2.9 | Supplier and third-party component changes since last review assessed | ☐ | |
| 2.2.10 | Performance profile assigned (see AAEF if applicable) | ☐ | |
| 2.2.11 | Governance documentation and AI inventory updated to reflect current reality | ☐ | |

**Summary findings:**

**Actions raised:**

| Action | Owner | Due Date |
|---|---|---|
| | | |

---

### 2.3 Ongoing Cycle Review Template

*(Copy this section for each subsequent cycle review: quarterly for Material/High, six-monthly for Low)*

**Review number:** _______ **Date conducted:** _______________________
**Conducted by:** _______________________ **Attendees:** _______________________

| # | Review Item | Status | Notes |
|---|---|---|---|
| 2.3.1 | Open actions from previous cycle reviewed | ☐ | |
| 2.3.2 | Focus dimension: still accurate, risk tier reconfirmed, third-party register current? | ☐ | |
| 2.3.3 | Roles dimension: all named individuals, supplier owners, and stop authority current? | ☐ | |
| 2.3.4 | Authority dimension: tier classification, limits, stop control, and traces current? | ☐ | |
| 2.3.5 | Metrics dimension: outcome metrics reviewed against baseline | ☐ | |
| 2.3.6 | Adoption reviewed against target | ☐ | |
| 2.3.7 | Governance and oversight quality metrics reviewed | ☐ | |
| 2.3.8 | Economic metrics reviewed (unit cost, oversight cost, cost trend) | ☐ | |
| 2.3.9 | Supplier and third-party component changes since last review assessed | ☐ | |
| 2.3.10 | Any regulatory or risk environment changes affecting this deployment? | ☐ | |
| 2.3.11 | Governance documentation and AI inventory updated | ☐ | |

**Summary findings:**

**Actions raised:**

| Action | Owner | Due Date |
|---|---|---|
| | | |

---

### 2.4 Boundary Violation Record

*(Complete a new entry for each boundary violation; sub-protocol of 8.3.6 AI Incident Protocol)*

| Field | Detail |
|---|---|
| Date of violation | |
| Tier or limit violated | Tier 2 / Tier 3 / Deny-by-default / Operational limit |
| Action type | |
| Description of violation | |
| Immediate containment action | |
| Impact assessment | |
| Root cause | |
| Governance review completed | ☐ |
| Governance review date | |
| Change to authority documentation? | Yes / No |
| Change description (if yes) | |

---

### 2.5 Decommissioning Assessment and Retirement Checklist

*(Complete if decommissioning criteria are triggered)*

| Field | Detail |
|---|---|
| Date of assessment | |
| Trigger condition | |
| Assessment conducted by | |
| Business owner notified | ☐ |
| Recommendation | Continue / Restrict / Suspend / Decommission |
| Rationale | |
| Decision | |
| Decision made by | |
| Decision date | |

**Retirement Procedure (complete when Decommission is decided, per 8.3.8):**

| # | Retirement Step | Complete | Date | Owner |
|---|---|---|---|---|
| R1 | Agent identities and credentials revoked | ☐ | | |
| R2 | Tool and connector access disabled | ☐ | | |
| R3 | Data handled or deleted per retention policy | ☐ | | |
| R4 | Decision trace logs preserved for required retention period | ☐ | | |
| R5 | Affected users and workers notified | ☐ | | |
| R6 | AI inventory updated to Retirement stage | ☐ | | |

---

### 2.6 Material Change Record

*(Complete for every material change defined in Specification 6.3.9)*

| Field | Detail |
|---|---|
| Change ID | |
| Date proposed | |
| Proposed by | |
| Change category | Model/version update / Prompt/instructions / New tool/connector / Data source / Channel/population / Authority tiers or limits |
| Description of change | |
| Risk tier reassessment required? | Yes / No *(if yes, attach updated 4.2.6)* |
| Adversarial & boundary re-testing completed | ☐ |
| AAEF re-evaluation completed *(if applicable)* | ☐ / N/A |
| Approved by Governance Accountable Owner | ☐ Name: ________________ Date: _______ |
| Release date | |

---

### 2.7 Stop Control Test Record

*(Complete before Production and at every cycle review for High-risk deployments)*

| Field | Detail |
|---|---|
| Test date | |
| Conducted by | |
| Stop authority holder participating | |
| Scope tested | Single agent / Workflow / Whole deployment |
| Credentials revoked within target time? | Yes / No |
| Queued actions halted cleanly? | Yes / No |
| Issues identified | |
| Remediation actions (if any) | |

---

### 2.8 AI Incident Record

*(Complete for any AI incident under Specification 8.3.6)*

| Field | Detail |
|---|---|
| Incident ID | |
| Date and time detected | |
| Severity level | Low / Medium / High / Critical |
| Incident category | Harmful/wrong output acted upon / Boundary violation / Data exposure / Security compromise (incl. prompt injection) / Supplier incident / Worker or customer harm |
| Summary of incident | |
| Containment actions (including stop control if invoked) | |
| Internal escalation completed | ☐ |
| Regulator or customer notification required? | Yes / No *(if yes, date notified: _______)* |
| Root cause analysis | |
| Post-incident governance review completed | ☐ Date: _______ |
| Actions raised in Action Register | |

---

## Document History

| Version | Date | Changed by | Changes |
|---|---|---|---|
| 1.0 | 2025 | Ian Loe | Initial completion |
| 1.1 | December 2026 | Ian Loe | Added Section 0 classification, v1.1 requirements (1.1.7-1.1.9, 1.2.8-1.2.9, 1.3.10-1.3.15, 1.4.8-1.4.9, 1.5.9-1.5.11), revised 1.3.4, updated cycle review templates, added 2.5 retirement steps and 2.6-2.8 records |

---

*FRAME is developed by Ian Loe, Tactics Solutions, and licensed under CC BY-NC 4.0.*
