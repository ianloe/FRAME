# Changelog

All notable changes to FRAME are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.1.0] - December 2026

### Added
- **Foundational Principle 2.5 (Governance Is Proportionate)**: scales governance effort with consequence of failure while preserving human accountability.
- **Section 3.1 (Deployment Lifecycle Stages)**: Ideation, Pilot (default 90-day limit and lighter gate), Production, and Retirement.
- **Section 3.2 (Risk Classification and Proportionality)**: seven-factor risk scoring into Low, Material, and High Risk Tiers, proportionality matrix across all requirements, and tier-calibrated review cadence.
- **Focus requirements 4.2.6-4.2.8**: Risk Classification, Third-Party Component Register, and Affected Workforce Statement.
- **Roles requirements 5.2.7-5.2.8**: Supplier Accountability and Stop Authority.
- **Authority requirements 6.3.5-6.3.10**: Agent Identity and Least Privilege, Operational Limits, Stop Control, Delegation and Authority Inheritance, Material Change Control, and Decision Trace.
- **Metrics category and requirements 7.3.6-7.3.7**: Economic Metrics (referencing the Agentic P&L Framework), Economic Metric Set, and Oversight Quality Metrics to detect approval fatigue.
- **Evaluation requirements 8.3.6-8.3.8**: AI Incident Protocol, Independent Review for High-risk deployments, and Retirement Procedure.
- **Section 9.3 (AI Inventory)**: enterprise-wide deployment inventory covering all tools, including pilots and unapproved tools.
- **Regulatory Crosswalk** (`docs/regulatory-crosswalk.md`): mappings to MAS AI Risk Management Guidelines, IMDA Model AI Governance Framework for Agentic AI (v1.5), EU AI Act and Digital Omnibus on AI, NSW Work Health and Safety Amendment (Digital Work Systems) Act 2026, NIST AI RMF 1.0, and ISO/IEC 42001:2023.
- **Governance Package Schema** (`schema/frame-package.schema.json` and `schema/example-frame-package.yaml`): machine-readable JSON Schema (draft 2020-12) and validated High-risk example.
- **Maturity Assessment Organisation-Level Indicators** (`O1-O3`), **Implementation Checklist Section 0** (Classification), and operational record templates (`2.6-2.8`).

### Changed
- Revised Authority Section 6.2 and 6.3.1 to a deny-by-default model where Tier 1 is an exhaustive allow-list, Tier 2 is an explicit confirmed-action list, unlisted actions are denied by default, and Tier 3 lists named hard-blocked prohibitions.
- Expanded Section 6.4 (Authority and Agentic Systems) to cover delegation inheritance and prompt-injection enforcement outside the model.
- Updated Section 8.2 Evaluation Cadence to follow the tier-based schedule in Section 3.2.
- Revised Section 8.3.5 Decommissioning Criteria to include material supplier failure and unmanageable risk reclassification.
- Updated Section 9.1 Pre-Deployment Checklist and Section 9.2 Governance Documentation Package to reflect v1.1 requirements.
- Updated Section 10.2 Regulatory Frameworks with verified 2026 developments and a link to the Regulatory Crosswalk.
- Updated `docs/maturity-assessment.md`, `docs/implementation-checklist.md`, `docs/practitioner-guide.md`, and `README.md` to Version 1.1.

### Fixed
- Fixed misaligned ASCII architecture diagram in `docs/specification.md`.
- Removed the word "proprietary" from the specification footer to align with the CC BY-NC 4.0 licence.
- Fixed the duplicated word typo ("is is") in `README.md`.

## [1.0.0] - 2025

### Added
- Initial publication of FRAME (Specification, Practitioner Guide, Maturity Assessment, and Implementation Checklist).
