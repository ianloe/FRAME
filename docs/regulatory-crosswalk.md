# FRAME: Regulatory Crosswalk

**Version 1.1**
**Author: Ian Loe, Tactics Solutions**

---

## Purpose and Disclaimer

This crosswalk maps FRAME v1.1 governance requirements to major AI regulatory and governance instruments. It is provided as a practical orientation aid for governance teams and auditors.

FRAME does not replace legal or regulatory advice, nor does it substitute for statutory compliance obligations. Readers must confirm requirements, commencement dates, and final adopted texts directly against the current official instruments in their jurisdictions. Where a mapping refers to a specific clause or article number not verified in the source summary, it is marked `[clause to be verified]`.

---

## 1. MAS Guidelines on Artificial Intelligence Risk Management (Singapore)

Issued 7 October 2026, following a consultation launched 13 November 2025. Applicable to financial institutions in Singapore. Proportionate in design: where AI failure is unlikely to have a material adverse impact, basic governance may suffice.

| Instrument area | FRAME requirement(s) | Notes |
|---|---|---|
| Board and senior management oversight | 4.2.5, 5.2.1, 5.2.6, 8.3.1, 8.3.2 | Governance Accountable Owner and Business Owner establish clear senior accountability and cycle review reporting (`[clause to be verified]`). |
| AI identification and inventory | 9.3, 4.2.6 | Section 9.3 mandates an AI inventory covering all deployments, including pilots and unapproved tools (`[clause to be verified]`). |
| Risk materiality assessment and proportionality | 2.5, 3.2, 4.2.6 | Three-tier Risk Classification (Low, Material, High) scales governance effort to materiality (`[clause to be verified]`). |
| AI life cycle controls: data management | 4.2.4, 4.2.7 | Scope boundaries and third-party component register document permitted data and external data flows (`[clause to be verified]`). |
| AI life cycle controls: human oversight | 5.2.4, 5.2.5, 5.2.8, 6.2 (Tier 2), 7.3.7 | Named review/approval authority, escalation paths, stop authority, and oversight quality metrics to detect approval fatigue (`[clause to be verified]`). |
| AI life cycle controls: testing and cybersecurity | 6.3.1, 6.3.2, 6.3.5, 6.3.6, 6.3.7, 6.4 | Deny-by-default technical enforcement, least-privilege agent identity, operational limits, stop control testing, and prompt-injection resilience (`[clause to be verified]`). |
| AI life cycle controls: monitoring and change management | 6.3.3, 6.3.9, 6.3.10, 8.2, 8.3.6 | Continuous operational monitoring, material change control (including provider model updates), decision traces, and incident protocol (`[clause to be verified]`). |
| Third-party AI risk | 4.2.7, 5.2.7, 8.3.5 | Third-party component register, named internal supplier accountability, contractual/notification obligations, and exit/decommissioning criteria (`[clause to be verified]`). |
| Capability and capacity | 5.2.2, 5.2.3, 5.2.7, 8.3.7 | Named internal technical and operational roles plus independent review for High-risk deployments (`[clause to be verified]`). |

---

## 2. IMDA Model AI Governance Framework for Agentic AI (Singapore)

Version 1.0 published 22 January 2026; version 1.5 published 20 May 2026. Version 1.5 adds safety components, multi-agent risks, third-party agent usage as a risk factor, and distinguishes platform provider responsibilities from system provider or app developer responsibilities.

| Instrument area | FRAME requirement(s) | Notes |
|---|---|---|
| Safety components: access controls | 6.3.1, 6.3.2, 6.3.5 | Deny-by-default action lists, technical enforcement outside the model, and distinct non-human agent identities with least-privilege credentials (`[clause to be verified]`). |
| Safety components: guardrails | 6.2 (Tier 3), 6.3.6, 6.3.7 | Hard-blocked Tier 3 prohibitions, quantitative operational limits, and tested stop control (`[clause to be verified]`). |
| Safety components: human approvals | 5.2.5, 5.2.8, 6.2 (Tier 2), 7.3.7 | Explicit human confirmation for Tier 2 actions, stop authority, and oversight quality metrics (`[clause to be verified]`). |
| Safety components: logging and monitoring | 6.3.10, 7.2, 8.2, 8.3.6 | Decision traces enabling full action reconstruction, continuous monitoring, and AI incident protocol (`[clause to be verified]`). |
| Multi-agent risks | 3.2, 6.3.8, 6.4 | Multi-agent complexity scored as a risk factor; delegation and authority inheritance rules prevent privilege escalation (`[clause to be verified]`). |
| Third-party agent usage as a risk factor | 3.2, 4.2.7, 5.2.7, 6.3.8 | Dependence on third-party models/tools/agents scored in 3.2; external agent authority never trusted by default (`[clause to be verified]`). |
| Platform provider vs. system provider or app developer responsibilities | 4.2.7, 5.2.2, 5.2.7, 6.3.9 | Third-party component register and supplier accountability distinguish internal deployment ownership from external platform/model obligations (`[clause to be verified]`). |

---

## 3. EU AI Act (Regulation (EU) 2024/1689) and Digital Omnibus on AI

Provisional political agreement on the Digital Omnibus on AI was reached on 7 May 2026. Under the Digital Omnibus on AI, high-risk obligations for standalone (Annex III) systems are deferred to 2 December 2027, and for high-risk AI embedded in regulated products (Annex I) to 2 August 2028. Readers should confirm the final adopted text.

| Instrument area | FRAME requirement(s) | Notes |
|---|---|---|
| Risk-based classification | 3.2, 4.2.6 | FRAME Risk Tiers (Low, Material, High) provide internal triage; legal classification under Annex I or Annex III must still be determined separately (`[clause to be verified]`). |
| Risk management system | 3.1, 4.2.4, 6.3.9, 8.2, 8.3.4 | Continuous lifecycle risk review, material change control, and action register (`[clause to be verified]`). |
| Human oversight | 5.2.4, 5.2.5, 5.2.8, 6.2 (Tier 2), 6.3.7, 7.3.7 | Named oversight roles, meaningful confirmation, stop control, and approval-fatigue monitoring (`[clause to be verified]`). |
| Record-keeping and logging | 6.3.10, 9.2 | Decision trace retention and governance documentation package (`[clause to be verified]`). |
| Post-market monitoring and serious incident reporting | 8.2, 8.3.6 | Tiered cycle reviews and AI incident protocol including external notification triggers (`[clause to be verified]`). |

---

## 4. NSW Work Health and Safety Amendment (Digital Work Systems) Act 2026 (Australia)

Passed NSW Parliament on 12 February 2026; assent on 18 February 2026. Extends the primary duty of care to cover risks from the use of digital work systems (defined to include algorithms, AI, automation, and online platforms) and adds a new section 21A duty concerning allocation of work by digital work systems. Key duties commence on a date to be proclaimed; readers should check commencement status.

| Instrument area | FRAME requirement(s) | Notes |
|---|---|---|
| Primary duty of care for digital work systems | 3.2, 4.2.8, 5.2.1, 8.3.6 | Affected population factor in 3.2, Affected Workforce Statement (4.2.8), Business Owner accountability, and worker harm in the AI Incident Protocol (`[clause to be verified]`). |
| Section 21A duty: allocation of work by digital work systems | 4.2.8 | Section 4.2.8 specifically identifies workers whose work is allocated, monitored, paced, or evaluated by the AI system and documents health, safety, and psychosocial risks (`[clause to be verified]`). |
| Worker consultation | 4.2.8 | Section 4.2.8 requires documenting how affected workers or their representatives were consulted (`[clause to be verified]`). |
| Ongoing monitoring and review of work-system risks | 6.3.9, 8.2, 8.3.5 | Material change control and cycle reviews reassess worker-safety impacts as the system changes (`[clause to be verified]`). |

---

## 5. NIST AI Risk Management Framework (AI RMF 1.0)

| Instrument area | FRAME requirement(s) | Notes |
|---|---|---|
| Govern | 2.3, 2.5, 3.2, 5.2.1-5.2.8, 9.3 | Accountability structures, risk proportionality, supplier accountability, and AI inventory. |
| Map | 4.2.1-4.2.8 | Domain, problem, outcome, scope boundaries, risk classification, third-party components, and affected workforce. |
| Measure | 7.2, 7.3.1-7.3.7 | Outcome, activity, governance, economic, and oversight quality metrics against baselines. |
| Manage | 6.3.1-6.3.10, 8.3.1-8.3.8 | Deny-by-default authority, limits, stop control, material change control, incident protocol, and retirement. |

---

## 6. ISO/IEC 42001:2023

ISO/IEC 42001:2023 is an AI management system standard. FRAME operates at the deployment level inside an ISO/IEC 42001 management system.

| Instrument area | FRAME requirement(s) | Notes |
|---|---|---|
| Context, leadership, and roles | 4.2.1-4.2.8, 5.2.1-5.2.8 | Deployment-level scope, stakeholder alignment, and named accountability (`[clause to be verified]`). |
| Planning and risk assessment | 3.1, 3.2, 4.2.6 | Lifecycle gating and seven-factor risk classification (`[clause to be verified]`). |
| Operation and technical controls | 6.3.1-6.3.10 | Authority tiers, least-privilege identity, limits, stop control, and change control (`[clause to be verified]`). |
| Performance evaluation and improvement | 7.3.1-7.3.7, 8.3.1-8.3.8, 9.3 | Metrics, tiered cycle reviews, independent review, action register, and AI inventory (`[clause to be verified]`). |

---

## Gaps FRAME Does Not Cover

Organisations must address the following obligations outside FRAME:

- **EU AI Act provider conformity assessment and CE marking**: formal conformity assessment procedures, EU declarations of conformity, notified body engagement, and EU database registration.
- **Sector-specific prudential and capital rules**: financial capital adequacy, model risk validation standards in banking/insurance beyond AI governance, or clinical device approvals (e.g., medical device software).
- **Statutory WHS enforcement and reporting mechanics**: jurisdiction-specific notifiable-incident reporting forms, union right-of-entry rules, and statutory officer due-diligence filings under work health and safety legislation.
- **Detailed technical security engineering**: cryptographic implementation, penetration testing methodologies, and infrastructure hardening standards.
- **Data protection legal bases**: statutory privacy impact assessments (DPIAs), cross-border transfer mechanisms, and data-subject rights workflows.

---

## References

- MAS Guidelines on Artificial Intelligence Risk Management: https://www.mas.gov.sg/-/media/mas-media-library/regulation/guidelines/bd/guidelines-on-artificial-intelligence-risk-management-for-financial-institutions/guidelines-on-artificial-intelligence-risk-management.pdf
- IMDA Model AI Governance Framework for Agentic AI: https://www.imda.gov.sg/-/media/imda/files/about/emerging-tech-and-research/artificial-intelligence/mgf-for-agentic-ai.pdf
- NSW Work Health and Safety Amendment (Digital Work Systems) Act 2026 (SafeWork NSW): https://www.safework.nsw.gov.au/legal-obligations/legislation/accordians/work-health-and-safety-amendment-digital-work-systems-act-2026-amendment-act

---

*FRAME is developed by Ian Loe, Tactics Solutions, and licensed under CC BY-NC 4.0.*
