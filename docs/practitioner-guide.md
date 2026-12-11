# FRAME: Practitioner Guide

**Version 1.1**
**Author: Ian Loe, Tactics Solutions**

---

## Introduction

This guide is for practitioners applying FRAME to an AI deployment. It assumes familiarity with the FRAME Specification (v1.1) and translates its requirements into actionable steps for each dimension.

The guide is structured around the two phases of FRAME application: pre-deployment governance (getting a deployment ready for Pilot or Production) and operational governance (maintaining governance discipline once the system is live).

---

## Part One: Pre-Deployment Governance

Pre-deployment governance is the process of working through each FRAME dimension before an AI system enters Production. The output is a completed governance documentation package that can be reviewed, approved, and maintained throughout the deployment lifecycle.

The time required scales with the deployment's Risk Tier:

- **Low risk**: a few days (focused on core Focus, named accountability, deny-by-default Tier 1/Tier 2 lists, non-human identity, and basic metrics).
- **Material risk**: approximately two weeks.
- **High risk**: four weeks or more, including adversarial testing, stop control testing, and independent readiness checks.

If you are running a **Pilot** first (maximum 90 days, restricted population, no Tier 2 actions with external parties unless separately approved), satisfy the lighter Pilot gate in Specification Section 3.1 before launch, then complete the full tier-appropriate requirements during the Pilot exit review before entering Production.

---

### Step 0: Classify the Deployment

Before convening a full governance working group, score the seven risk factors in Specification Section 3.2 as **Low**, **Medium**, or **High**:

1. Degree of autonomy
2. Reversibility of actions
3. Affected population (internal staff, customers, public, or workers whose work is allocated by the system)
4. Data sensitivity (personal data, confidential, or regulated data)
5. Financial or operational impact
6. Dependence on third-party models, tools, or agents
7. Multi-agent complexity

**Apply the rule:** If both degree of autonomy and irreversibility of actions score High, the deployment is **High** risk. Otherwise, take the highest tier scored on two or more factors (or the median score if no tier appears twice).

**Worked Example A (Low Risk): Internal Document Summarisation Copilot**
- Autonomy: Low (drafts summaries only; human reads and decides).
- Reversibility: Low (no records modified; outputs are advisory).
- Affected population: Low (internal staff only).
- Data sensitivity: Medium (internal operational documents, no regulated customer PII).
- Financial/operational impact: Low.
- Third-party dependence: Medium (hosted foundation model API).
- Multi-agent complexity: Low (single model call).
- *Result:* Only two Mediums and five Lows; no High on autonomy plus irreversibility. **Risk Tier: Low.** The team completes the required Low-tier subset in a few days and schedules six-monthly cycle reviews.

**Worked Example B (High Risk): Autonomous Refund and Billing Agent**
- Autonomy: High (issues refunds and updates billing records autonomously within limits).
- Reversibility: High (outbound payments and ledger entries are difficult or impossible to reverse cleanly).
- Affected population: High (external customers).
- Data sensitivity: High (customer PII and payment/billing records).
- Financial/operational impact: High.
- Third-party dependence: Medium (external LLM and payment gateway MCP/API).
- Multi-agent complexity: Medium (triage agent delegates to billing agent).
- *Result:* High on both autonomy and irreversibility. **Risk Tier: High.** Every FRAME requirement applies, including economic metrics, monthly operational reviews, quarterly cycle reviews, and an annual independent review.

Record the deployment in the organisation's **AI Inventory** (Specification 9.3) as soon as classification is complete.

---

### Step 1: Convene the Right People

Before starting the FRAME process, confirm that you have access to the following:

- The **business owner**: the person accountable for the outcomes the AI system is meant to deliver. If you cannot identify this person, the deployment is not ready to proceed.
- The **technology accountable owner**: the person responsible for the system's technical operation.
- A **compliance or risk representative**: relevant if the deployment touches regulated data, regulated decisions, or a regulated industry.
- The **development or vendor team**: for technical input on authority boundary enforcement and monitoring capability.

FRAME is a governance process, not a technical process. The business owner must be actively involved, not consulted at the end.

---

### Step 2: Define Focus

Sit down with the business owner and work through the Focus components in sequence. Do not move to Roles until Focus is complete and approved.

**Domain Statement**

Ask: *Where exactly does this AI system operate, and where does it not?*

Write a domain statement that is specific enough to exclude adjacent domains. If you cannot articulate what the system will not do, the domain statement is too broad.

Test: read the domain statement to someone unfamiliar with the deployment. If they cannot tell you what the system does and does not do, rewrite it.

**Problem Definition**

Ask: *What is broken, slow, or missing today that this system addresses?*

Avoid describing the AI solution in the problem definition. The problem should be describable without reference to AI.

Test: if the problem definition would still be valid if you replaced the AI system with a human worker, it is well framed.

**Outcome Statement**

Ask: *If this works, what is different six months from now?*

The outcome statement must describe a change in operational reality, not a change in system activity. "Customers receive faster responses" is an outcome. "The system processes queries faster" is activity.

Write the outcome statement before you select metrics. The outcome statement drives metric selection; metrics should not drive outcome definition.

**Scope Boundaries**

Ask: *What populations, data types, decisions, and channels are in scope? What is explicitly out?*

Document both. The out-of-scope list is as important as the in-scope list, particularly for systems that will interact with end users or process sensitive data.

**Third-Party Component Register (4.2.7)**

Do not stop at the primary vendor contract. Walk through the architecture with the technical team and list every external dependency: foundation models and pinned versions, model providers, agent orchestration platforms, MCP servers or API connectors, third-party agents, and external data feeds. For each entry, record the supplier, its function, the data it receives, and how version or behaviour changes are notified.

**Affected Workforce Statement (4.2.8)**

If the system allocates, monitors, paces, or evaluates workers' tasks, document which roles are affected, the health, safety, and psychosocial risks (such as unreasonable pacing, loss of autonomy, or algorithmic surveillance stress), and how those workers or their representatives were consulted before deployment.

---

### Step 3: Assign Roles

Work through the eight role requirements. For each role, identify a named individual, not a team or function.

If you cannot name an individual for a role, that is a governance gap that must be resolved before deployment. Common blockers:

- **Business Owner unclear**: the deployment is serving multiple business units without a clear primary owner. Resolve by designating a lead owner with authority to make governance decisions, even if other units are stakeholders.
- **Technology Accountable Owner unclear**: the system is procured from a vendor with no internal technical owner. Designate an internal owner who is accountable for vendor performance and governance compliance. The vendor cannot hold this role.
- **Governance Accountable Owner defaulting to the technology team**: reassign to a senior leader outside the development or procurement chain.
- **Supplier Accountability unassigned (5.2.7)**: procurement manages the commercial contract, but nobody owns change notifications or exit planning. Assign an internal technical or operational owner for every component in the 4.2.7 register.
- **Stop Authority unclear (5.2.8)**: confirm named individuals hold stop authority and that coverage exists across all operating hours.

Document the escalation path in enough detail to be actionable. Include: trigger conditions (what the AI system does that generates an escalation), recipient (who receives it), channel (how it arrives), expected response time, and the authority the recipient has to act.

Test the escalation path before deployment. Send a test escalation and confirm it arrives, is understood, and can be acted upon.

---

### Step 4: Define Authority Boundaries

This step requires input from the development or vendor team alongside the business owner and risk representative.

**Build the Tier Classification (Deny-by-Default)**

List every action type available to the AI system. Group them into:
- **Tier 1 (autonomous)**: an explicit, exhaustive allow-list.
- **Tier 2 (confirmed)**: an explicit list of actions permitted only after human confirmation.
- **Tier 3 (prohibited)**: named hard-blocked actions whose consequence is severe.

Any action not on the Tier 1 or Tier 2 list is **denied by default** and must be technically blocked outside the model.

Common mistakes to avoid:
- Classifying broad action categories (e.g. "respond to customer queries") rather than specific action types (e.g. "send a standard acknowledgement message", "issue a refund under USD 50", "update a customer record"). Governance requires specificity.
- Leaving Tier 3 empty or relying on prompt instructions ("never do X") instead of technical enforcement. At minimum, hard-block actions such as unrestricted financial transfers, unapproved external communications, and permanent data deletion.

**Designing Agent Controls**

For Material and High-risk agentic deployments, pair the tier list with five technical controls:

1. **Deny-by-default enforcement**: Enforce Tier 1, Tier 2, Tier 3, and unlisted-action blocking in the tool gateway or orchestration layer, never inside the system prompt alone. Prompt injection through retrieved documents, tool outputs, or other agents is the primary way boundaries are tested in practice.
2. **Agent identity and least privilege (6.3.5)**: Give each agent a distinct non-human service identity with credentials scoped strictly to its Tier 1 and Tier 2 actions. Never run an agent on a human user's personal credentials or a shared catch-all service account.
3. **Operational limits (6.3.6)**: Set hard quantitative caps per run and per day (transaction value, records modified, outbound messages, compute/API spend). Treat limit breaches as boundary violations.
4. **Stop control testing (6.3.7)**: Before Production (and at every cycle review for High-risk systems), run a live test confirming you can halt an agent or workflow, revoke its credentials, and stop queued actions.
5. **Delegation in multi-agent workflows (6.3.8)**: Ensure an agent cannot pass broader permissions to a sub-agent or tool than it holds itself, never trust authority claims arriving from third-party agents, and log the full delegation chain (decision trace 6.3.10).

**Worked Example: Authority Table for the High-Risk Refund Agent**

| Authority Tier / Control | Permitted / Blocked Actions and Limits |
|---|---|
| **Tier 1 (Autonomous)** | Read order and invoice history; post internal case note; issue refund up to **USD 50** (or **SGD 65**) for verified duplicate charges. |
| **Tier 2 (Confirmed)** | Issue refund between **USD 50.01 and USD 500**; apply billing credit adjustment; send customer-facing settlement email. |
| **Tier 3 (Prohibited)** | Issue refund above **USD 500**; modify bank/payout account details; delete customer or ledger records; disable audit logging. |
| **Unlisted Actions** | Denied by default and technically blocked at the billing API gateway. |
| **Operational Limits** | Max 1 refund per order; max **USD 2,500** total autonomous refunds per day; max 20 tool calls per run; max **USD 5** model/API spend per run. |

**Document Material Change Control**

Define the material change list (6.3.9) covering model or version changes (including provider-side updates), prompt/instruction changes, new tools or data sources, new channels, and limit/tier changes. Require re-testing and Governance Accountable Owner sign-off before release.

---

### Step 5: Define Metrics

Return to the outcome statement from Step 2. For each outcome described, define at least one measurable metric.

**Select Outcome Metrics**

For each outcome metric, document:
- What is being measured
- How it is measured (data source, calculation method)
- Measurement frequency
- Who is responsible for producing the measurement
- Baseline value (measured before deployment)

If you cannot measure a baseline before deployment, you cannot demonstrate that the AI system created change. This is a hard requirement for Material and High-risk deployments.

**Designate Leading and Lagging Indicators**

Leading indicators are measurable early and signal whether the conditions for value creation are in place. They include: adoption rate, task completion rate, escalation accuracy, and system uptime. They do not prove value; they signal whether value is likely to accumulate.

Lagging indicators are the actual outcome measures. They require sufficient time to accumulate before meaningful assessment is possible. Designate a minimum assessment period for each lagging indicator. In most enterprise AI deployments, lagging indicators should not be formally assessed before 90 days.

**Define the Adoption Metric**

Define how adoption will be measured: what counts as an active user, what usage pattern constitutes genuine integration versus occasional or reluctant use, and what the target adoption rate is. The adoption metric must be included in every governance review.

**Measure Oversight Cost and Detect Approval Fatigue**

For High-risk deployments (and recommended for Material), capture **Economic Metrics (7.3.6)** against the pre-deployment process cost baseline. Include not only model/API and infrastructure spend, but also the cost of human oversight time: multiply Tier 2 review volume by average reviewer time and loaded hourly rate so ROI is never overstated.

For any deployment with Tier 2 actions, instrument **Oversight Quality Metrics (7.3.7)**: approval rate, median review time per approval, rejection rate, and post-approval error rate. If reviewers approve nearly 100% of proposals in a few seconds, approval fatigue has turned Tier 2 confirmation into a rubber stamp.

---

### Step 6: Establish the Evaluation Structure

**Set the Review Schedule**

Book the first cycle review before deployment. If you cannot schedule the first review, operational pressure will prevent it from happening.

Match the cadence to the deployment's Risk Tier:
- **30-day check-in**: operational health, early adoption signal, any boundary concerns (all tiers).
- **90-day cycle review**: first formal FRAME review across all applicable dimensions.
- **Ongoing cadence**: High risk = monthly operational review plus quarterly cycle review; Material risk = quarterly cycle review; Low risk = six-monthly cycle review.
- **Annual strategic review**: all tiers (includes risk tier reclassification).
- **Annual independent review**: required for High-risk deployments (8.3.7).

**Define the Review Methodology and Incident/Retirement Readiness**

Specify what each cycle review covers, what evidence is required, who must attend, and how findings are documented. Set up the Governance Action Register, the AI Incident Protocol (8.3.6), and the Retirement Procedure (8.3.8) before deployment.

---

## Part Two: Operational Governance

Once the AI system is in production, governance shifts from definition to maintenance. The primary governance activities are monitoring, cycle reviews, change control, incident management, and action management.

---

### Continuous Monitoring

Operational monitoring is not a governance review. It is the data collection function that makes governance reviews possible. Ensure the following are in place from day one:

- Activity metric and operational limit dashboards visible to the Operational Oversight role
- Automated alerting for boundary violations, limit breaches, and escalation failures
- Decision trace and audit trail logging (6.3.10) that satisfies the evidence requirements for cycle reviews

Do not wait for a cycle review to identify a boundary violation. Violations require immediate response under the AI Incident Protocol (8.3.6) and Boundary Violation Protocol (6.3.4), regardless of review schedule.

---

### Conducting a Cycle Review

A well-run cycle review follows a consistent structure:

1. **Open the action register**: review outstanding actions from the previous cycle. Close completed items, escalate overdue items, carry forward items with updated status.
2. **Review activity metrics and operational limits**: confirm operational health and limit adherence. Flag anomalies for investigation.
3. **Review outcome and economic metrics**: assess progress against baseline, including unit cost per outcome and oversight cost. For lagging indicators, confirm whether the assessment period has elapsed before drawing conclusions.
4. **Review adoption**: assess current adoption rate against target. If adoption is declining, this is a priority concern regardless of performance metrics.
5. **Review governance and oversight quality compliance**: boundary adherence rate, escalation accuracy, audit trail completeness, and Tier 2 oversight quality metrics (check for approval fatigue).
6. **Review supplier and material changes**: assess any third-party component or provider model updates since the last review and confirm risk tier classification remains accurate.
7. **Assess each FRAME dimension**: has anything changed that requires a governance update? New use cases, changed risk appetite, regulatory developments, team changes?
8. **Record findings and actions**: document the review outcome and any new actions in the action register.

The cycle review should produce a one-page governance summary that can be presented to the Governance Accountable Owner and, where relevant, to a risk or audit function.

---

### Managing Model and Supplier Change

Provider-side model updates, prompt edits, and new tool connectors frequently alter agent behaviour without changing application code. Treat every item in Section 6.3.9 as a **material change**:

- **Pin versions where possible**: configure explicit model version identifiers rather than floating aliases, and require supplier notification periods in 5.2.7.
- **Maintain a regression test set**: keep a repeatable suite of functional, adversarial, and boundary-enforcement tests (including prompt injection cases). Run it before promoting any model, prompt, or tool change.
- **Reclassify and sign off**: record the change in the Material Change Record, check whether the Risk Tier has shifted, and obtain Governance Accountable Owner sign-off before release.

---

### Running an AI Incident

When an AI incident occurs (harmful or wrong output acted upon, boundary violation, data exposure, prompt injection compromise, supplier outage/breach, or worker/customer harm), follow the AI Incident Protocol (8.3.6):

1. **Triage severity**: classify the incident according to pre-defined severity levels.
2. **Contain**: invoke the Stop Control (6.3.7) if the agent or workflow poses ongoing risk; revoke compromised credentials and halt queued actions.
3. **Escalate and notify**: notify the Business Owner, Technology Accountable Owner, Governance Accountable Owner, and (where required by law or contract) regulators, customers, or affected workers.
4. **Preserve evidence**: lock down decision traces (6.3.10) for the affected period.
5. **Post-incident review**: conduct root cause analysis, update authority boundaries or operational limits, and log corrective actions in the Governance Action Register.

---

### Managing Governance Drift

Governance drift occurs when the documented governance framework diverges from actual practice. It is the most common governance failure mode in enterprise AI deployments and is rarely the result of deliberate non-compliance. It happens because operational teams adapt to practical realities without updating governance documentation.

Signs of governance drift:
- The tier classification no longer reflects what the system actually does
- Third-party components or model versions have changed without updating the 4.2.7 register
- Named role holders have changed without the governance documentation being updated
- Tier 2 approvals show near-100% approval in seconds (approval fatigue)
- Metrics are being reported that were not in the original metric set, while original metrics are no longer tracked
- Escalation paths have been informally modified

Prevent governance drift through disciplined cycle reviews that explicitly check each FRAME dimension against current operational reality, not just against the previous review's findings.

---

### When to Trigger an Unscheduled Review

The following events should trigger an unscheduled governance review, regardless of the regular cycle schedule:

- A Tier 3 boundary violation or repeated operational limit breaches
- A significant AI incident involving an output that caused harm or nearly caused harm
- A material change in the regulatory environment affecting the deployment's domain
- A change in the business owner or governance accountable owner
- A material change in the AI system's capabilities (6.3.9), including provider-side model updates, scope expansion, or new integrations
- Adoption declining below 50% of target for two consecutive months

---

## Appendix: Common Questions

**Does every AI tool need full FRAME?**

No. Principle 2.5 (Governance Is Proportionate) scales governance effort to the deployment's Risk Tier. A Low-risk internal copilot only requires the streamlined Low-tier subset (Focus 4.2.1-4.2.4 and 4.2.6, Roles 5.2.1, 5.2.2 and 5.2.6, Authority 6.3.1 and 6.3.5, Metrics 7.3.1 and 7.3.4, and Evaluation 8.3.1 and 8.3.4) with six-monthly cycle reviews. Material and High-risk deployments carry the fuller governance set.

**How does FRAME treat a vendor's model update?**

A vendor or provider-side model update is treated as a **material change** under Section 6.3.9. Even if the vendor states the update is minor, it can alter tool calling, refusal behaviour, or edge-case reliability. The internal Supplier Accountability owner (5.2.7) must track deprecation and version notices, run the deployment's regression and boundary tests against the new version, check whether the Risk Tier or AAEF profile has changed, and obtain Governance Accountable Owner sign-off before production cutover.

**How does FRAME relate to the MAS AI Risk Management Guidelines?**

For financial institutions in Singapore, FRAME's structure aligns directly with the MAS Guidelines on Artificial Intelligence Risk Management (issued 7 October 2026): FRAME's AI Inventory (9.3) supports AI identification and inventory; Risk Classification (3.2, 4.2.6) supports risk materiality assessment and proportionate governance; Roles (Section 5) support senior management oversight and third-party accountability; Authority and Evaluation (Sections 6 and 8) support lifecycle controls, human oversight, testing, cybersecurity, monitoring, and change management. See [docs/regulatory-crosswalk.md](regulatory-crosswalk.md) for the detailed mapping.

**How long does a cycle review take?**

A well-prepared cycle review for a single AI deployment should take 60 to 90 minutes (shorter for Low-risk deployments). Preparation (pulling metrics, reviewing the action register, preparing the governance summary) typically takes two to three hours. If reviews are consistently taking longer, the methodology is too complex or the governance documentation is not being maintained between reviews.

**What if the business owner is not engaged?**

This is a governance risk. Escalate to the Governance Accountable Owner. An AI deployment without an engaged business owner has no mechanism for outcome accountability. If engagement cannot be secured, consider whether the deployment should be in production.

**Can FRAME be applied retrospectively to a system already in production?**

Yes, but with additional care. Start with Step 0 (Risk Classification) and Focus, and work forward. Treat any gaps as governance actions with short deadlines. Pay particular attention to the baseline problem: if no pre-deployment baseline was established, work with the business owner to define a proxy baseline from available historical data or accept that the deployment cannot demonstrate change relative to pre-AI state.

**How does FRAME apply to AI systems procured from vendors?**

FRAME applies to the deployment, not the system. The vendor is responsible for the AI system's technical performance within the contracted specification. The organisation deploying the system is responsible for its governance. Vendor SLAs satisfy some technical requirements but do not satisfy governance requirements. The Technology Accountable Owner, Supplier Accountability owner, and Governance Accountable Owner must be internal roles.

---

*FRAME is developed by Ian Loe, Tactics Solutions, and licensed under CC BY-NC 4.0.*
