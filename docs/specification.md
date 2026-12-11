# FRAME: Framework Specification

**Version 1.1**
**Author: Ian Loe, Tactics Solutions**

---

## 1. Purpose and Scope

FRAME is a governance framework for enterprise AI deployment. It provides a structured, domain-agnostic approach to defining, operating, and evaluating AI systems in production environments, with particular application to autonomous and agentic deployments.

FRAME addresses a gap in existing governance approaches. Most AI governance guidance available to practitioners is either too abstract to operationalise (principle-level ethics frameworks) or too narrow to generalise (single-use-case compliance checklists). FRAME occupies the middle ground: structured enough to enforce governance discipline, flexible enough to apply across deployment types, industries, and organisational contexts.

The framework is applicable to:

- Conversational AI and copilot deployments
- Agentic and autonomous AI systems
- AI-assisted decision support in regulated functions
- Cross-functional AI platforms serving multiple business units
- AI systems operating as components of larger orchestrated pipelines

FRAME is not a technical standard. It does not specify model architectures, infrastructure configurations, or software engineering practices. It is a governance framework: it specifies what decisions must be made, who must make them, how performance must be measured, and how ongoing accountability must be maintained.

---

## 2. Foundational Principles

FRAME is built on five foundational principles that inform the design of each dimension.

### 2.1 Governance Precedes Deployment

AI governance is not a post-deployment activity. It is a pre-condition for deployment. Organisations that deploy first and govern later systematically expose themselves to accountability gaps, measurement failures, and incidents that could have been prevented by upstream governance discipline.

FRAME requires that each of its five dimensions is addressed before an AI system enters production. Partial completion of the applicable requirement set is a deployment risk, not a minor compliance gap.

### 2.2 Outcomes Over Activity

Governance-grade measurement is anchored to what changes as a result of the AI system's operation, not to what the AI system does. Activity metrics have their place in operational monitoring. They are not sufficient for governance accountability.

Every FRAME deployment must define its outcome measures before deployment. Post-hoc rationalisation of metrics is a governance failure.

### 2.3 Accountability Is Human

AI systems do not hold accountability. Humans do. FRAME requires that for every AI deployment, there is an identifiable human or human body that is accountable for the system's outcomes, its governance compliance, and its ongoing operation. Distributed accountability is no accountability.

### 2.4 Governance Is Continuous

Deployment is not the end of the governance lifecycle. It is the beginning of the operational governance phase. FRAME evaluation is not a one-time post-deployment check. It is a continuous function, executed on a defined cadence, with formal review and documented outcomes.

### 2.5 Governance Is Proportionate

Governance effort scales with the consequence of failure. A low-risk internal copilot and an autonomous agent that moves money or changes records must not carry the same governance burden. FRAME applies every requirement to High-risk deployments and a defined subset to lower tiers, as set out in Section 3.2. Proportionality reduces effort; it never removes accountability (Principle 2.3).

---

## 3. Framework Architecture

FRAME organises AI governance across five dimensions. The dimensions are not sequential steps. They are concurrent governance concerns, each of which must be addressed and maintained throughout the deployment lifecycle.

```
┌───────────────────────────────────────────────────┐
│                       FRAME                       │
├──────────┬──────────┬──────────────┬──────────────┤
│  Focus   │  Roles   │  Authority   │   Metrics    │
│          │          │              │              │
│  What    │  Who     │  Scope       │  How         │
│  and why │  does    │  of          │  success is  │
│          │  what    │  action      │  measured    │
├──────────┴──────────┴──────────────┴──────────────┤
│                    Evaluation                     │
│           Continuous governance review            │
└───────────────────────────────────────────────────┘
```

Each dimension has a defined set of governance requirements, documented in sections 4 through 8 below.

### 3.1 Deployment Lifecycle Stages

FRAME defines four lifecycle stages for an AI deployment:

- **Ideation**: Initial problem framing, feasibility assessment, and preliminary risk screening before technical build or procurement commits.
- **Pilot**: A time-limited trial (default maximum of 90 days) with a restricted user or data population. No Tier 2 actions with external parties are permitted during Pilot unless separately approved by the Governance Accountable Owner. Minimum requirements for entry into Pilot are Focus 4.2.1, 4.2.3, and 4.2.6, Roles 5.2.1 and 5.2.6, Authority 6.3.1, 6.3.5, and 6.3.7, and a documented pilot exit review before any transition to Production.
- **Production**: Full operational deployment. All requirements applicable to the deployment's Risk Tier (Section 3.2) must be satisfied before entry into Production.
- **Retirement**: Formal decommissioning of the AI system, governed by the retirement procedure in Section 8.3.8.

Principle 2.1 (Governance Precedes Deployment) applies in full to entry into Production, while the lighter Pilot gate applies to entry into Pilot.

### 3.2 Risk Classification and Proportionality

Every deployment is assigned one of three **Risk Tiers**: **Low**, **Material**, or **High**. Risk Tiers classify the overall risk of the deployment and are distinct from Authority Tiers 1 to 3 (Section 6.2), which classify individual AI actions.

Seven classification factors are scored as Low, Medium, or High:

1. Degree of autonomy
2. Reversibility of actions
3. Affected population (internal staff, customers, public, or workers whose work is allocated by the system)
4. Data sensitivity (personal data, confidential, or regulated data)
5. Financial or operational impact
6. Dependence on third-party models, tools, or agents
7. Multi-agent complexity

**Classification rule:** Any deployment that scores High on both degree of autonomy and irreversibility of actions is automatically classified as **High** risk. Otherwise, the deployment takes the highest tier scored on two or more factors (or the median factor score if no tier appears twice).

The table below sets out which requirements apply to each Risk Tier:

| Requirement | Low | Material | High |
|---|---|---|---|
| **Focus** | | | |
| 4.2.1 Domain Statement | Required | Required | Required |
| 4.2.2 Problem Definition | Required | Required | Required |
| 4.2.3 Outcome Statement | Required | Required | Required |
| 4.2.4 Scope Boundaries | Required | Required | Required |
| 4.2.5 Stakeholder Alignment | Recommended | Required | Required |
| 4.2.6 Risk Classification | Required | Required | Required |
| 4.2.7 Third-Party Component Register | Recommended | Required | Required |
| 4.2.8 Affected Workforce Statement | Recommended (Required if work allocated/monitored) | Required (where applicable) | Required (where applicable) |
| **Roles** | | | |
| 5.2.1 Business Owner | Required | Required | Required |
| 5.2.2 Technology Accountable Owner | Required | Required | Required |
| 5.2.3 Operational Oversight Role | Recommended | Required | Required |
| 5.2.4 Escalation Path | Recommended | Required | Required |
| 5.2.5 Review and Approval Authority | Recommended | Required | Required |
| 5.2.6 Governance Accountable Owner | Required | Required | Required |
| 5.2.7 Supplier Accountability | Recommended | Required | Required |
| 5.2.8 Stop Authority | Recommended | Required | Required |
| **Authority** | | | |
| 6.3.1 Tier Classification | Required | Required | Required |
| 6.3.2 Technical Enforcement | Recommended | Required | Required |
| 6.3.3 Boundary Change Control | Recommended | Required | Required |
| 6.3.4 Boundary Violation Protocol | Recommended | Required | Required |
| 6.3.5 Agent Identity and Least Privilege | Required | Required | Required |
| 6.3.6 Operational Limits | Recommended | Required | Required |
| 6.3.7 Stop Control | Recommended | Required | Required |
| 6.3.8 Delegation and Authority Inheritance | Recommended | Required | Required |
| 6.3.9 Material Change Control | Recommended | Required | Required |
| 6.3.10 Decision Trace | Recommended | Required | Required |
| **Metrics** | | | |
| 7.3.1 Outcome Metric Set | Required | Required | Required |
| 7.3.2 Baseline Assessment | Recommended | Required | Required |
| 7.3.3 Leading and Lagging Indicators | Recommended | Required | Required |
| 7.3.4 Adoption Metric | Required | Required | Required |
| 7.3.5 Reporting Cadence | Recommended | Required | Required |
| 7.3.6 Economic Metric Set | Recommended | Recommended | Required |
| 7.3.7 Oversight Quality Metrics | Recommended | Required | Required |
| **Evaluation** | | | |
| 8.3.1 Review Schedule | Required | Required | Required |
| 8.3.2 Review Methodology | Recommended | Required | Required |
| 8.3.3 Adoption Review | Recommended | Required | Required |
| 8.3.4 Governance Action Register | Required | Required | Required |
| 8.3.5 Decommissioning Criteria | Recommended | Required | Required |
| 8.3.6 AI Incident Protocol | Recommended | Required | Required |
| 8.3.7 Independent Review | Not required | Recommended | Required |
| 8.3.8 Retirement Procedure | Recommended | Required | Required |

**Review cadence by tier:**

- **High**: Monthly operational review plus quarterly cycle review.
- **Material**: Quarterly cycle review.
- **Low**: Six-monthly cycle review.
- **All tiers**: Annual strategic review.

**Reclassification:** The Risk Tier is reassessed at every annual strategic review and whenever a material change (Section 6.3.9) occurs.

---

## 4. Dimension One: Focus

### 4.1 Definition

Focus defines the domain, scope, and intended outcome of the AI deployment. It establishes what the AI system is for, what problem it is solving, what population it serves, and what a successful outcome looks like.

### 4.2 Governance Requirements

An AI deployment satisfies the Focus dimension when the following are documented and approved before deployment:

**4.2.1 Domain Statement**
A clear description of the operational domain in which the AI system will operate. The domain statement should be specific enough to bound the system's scope and exclude adjacent domains in which the system is not authorised to operate.

*Example: "Customer service enquiry handling for residential property management, covering maintenance requests, lease queries, and payment status. Excludes legal disputes, complaints escalations, and any communication involving third-party contractors."*

**4.2.2 Problem Definition**
A statement of the specific problem the AI system is deployed to address. The problem definition should describe the current state, the gap or inefficiency being addressed, and why AI is the appropriate intervention.

**4.2.3 Outcome Statement**
An explicit definition of what success looks like, expressed in terms of measurable changes to operational outcomes, customer experience, or organisational capability. The outcome statement is the basis for the Metrics dimension and must be defined before metrics are selected.

**4.2.4 Scope Boundaries**
Explicit definition of what is in scope and out of scope for the AI system. Scope boundaries should address: the populations the system serves, the data it is permitted to access, the decisions it is permitted to influence, and the channels or interfaces through which it operates.

**4.2.5 Stakeholder Alignment**
Documentation that the Focus definition has been reviewed and approved by the relevant business owner, the technology accountable owner, and any compliance or risk function with oversight of the domain.

**4.2.6 Risk Classification**
Documented Risk Tier (Low, Material, High) with the factor scores and rationale from Section 3.2, approved by the Governance Accountable Owner.

**4.2.7 Third-Party Component Register**
A list of every external component the deployment depends on: foundation model and version, model provider, agent platform, tools, MCP servers or other tool connectors, third-party agents, and data providers. For each component, the register documents the supplier, what it does, what data it receives, and how changes are notified.

**4.2.8 Affected Workforce Statement**
Identification of workers whose work is allocated, monitored, paced, or evaluated by the AI system, the health, safety, and psychosocial risks this creates, and how those workers or their representatives were consulted. Required where the system allocates or monitors work.

### 4.3 Common Failures

- Outcome statements that describe AI activity ("the system will process 10,000 queries per month") rather than operational outcomes ("customer query resolution time will decrease by 20%")
- Scope boundaries that are too broad to enforce, leaving the system's actual operating domain undefined in practice
- Focus definition completed by the technology team without business owner review or approval
- Risk tier assigned once at design time and never revisited as autonomy or scope grows
- Third-party components omitted because they sit "inside" a vendor platform

---

## 5. Dimension Two: Roles

### 5.1 Definition

Roles establishes who is responsible for what across the AI deployment lifecycle. It defines human oversight responsibilities, escalation paths, accountability for AI outputs, and the boundaries between human and AI decision authority.

### 5.2 Governance Requirements

An AI deployment satisfies the Roles dimension when the following are documented and assigned before deployment:

**5.2.1 Business Owner**
The individual or body with accountability for the business outcomes the AI system is deployed to achieve. The business owner approves the Focus definition, owns the outcome metrics, and is accountable for governance compliance in their domain.

**5.2.2 Technology Accountable Owner**
The individual with accountability for the AI system's technical operation, performance, and security. This role is distinct from the development or vendor team responsible for building or maintaining the system.

**5.2.3 Operational Oversight Role**
The individual or team responsible for day-to-day monitoring of the AI system's operation, including performance monitoring, escalation handling, and incident response. In smaller deployments this may be the same person as the Technology Accountable Owner; in larger deployments it is typically a distinct operational function.

**5.2.4 Escalation Path**
A documented escalation path that defines: what conditions trigger escalation from the AI system to a human, who receives the escalation, what response time is required, and what authority the receiving human has to act.

**5.2.5 Review and Approval Authority**
For AI systems that produce outputs that feed into consequential decisions, documentation of who reviews AI outputs before they are acted upon, and under what conditions AI outputs may be acted upon without additional human review.

**5.2.6 Governance Accountable Owner**
The individual accountable for ensuring that the FRAME governance framework is maintained for this deployment. In most organisations this will be a senior technology or risk leader. This role cannot be delegated to the development or vendor team.

**5.2.7 Supplier Accountability**
For each component in the 4.2.7 register: the named internal owner of the supplier relationship, the supplier's obligations (change notification, incident notification, data handling, model version pinning or deprecation notice), and the exit plan if the supplier fails or changes terms.

**5.2.8 Stop Authority**
The named individuals authorised to invoke the stop control defined in 6.3.7, with at least one available at all times the system operates.

### 5.3 Common Failures

- Role assignments that identify teams rather than named individuals, producing diffuse accountability
- Escalation paths that exist on paper but have not been tested or communicated to the relevant human recipients
- Governance accountable ownership assigned to the technology team responsible for building the system, creating a conflict of interest
- Approval fatigue: human reviewers in Tier 2 approve almost everything with minimal review time, turning confirmation into a rubber stamp. Oversight exists on paper but not in practice
- Supplier relationships owned by procurement only, with no technical owner able to assess model or tool changes

---

## 6. Dimension Three: Authority

### 6.1 Definition

Authority defines the decision rights of the AI system: what it can act on autonomously, what requires human confirmation before action is taken, and what is outside its permitted scope entirely.

Authority boundaries are the primary mechanism for managing risk in agentic deployments. They must be explicit, documented, and enforced technically where possible.

### 6.2 Authority Tiers

FRAME operates on a deny-by-default model across three authority tiers for AI system actions:

**Tier 1: Autonomous Action**
An explicit, exhaustive allow-list of actions the AI system may take without human confirmation. Tier 1 actions are low-consequence, reversible, or both.

**Tier 2: Confirmed Action**
An explicit list of actions the AI system may propose and execute only with explicit human confirmation. Tier 2 actions have material consequences, are difficult to reverse, or involve external parties. The system presents the proposed action and waits for approval before proceeding.

**Deny-by-Default Rule:** Any action not on the Tier 1 or Tier 2 list is denied by default and must be technically blocked.

**Tier 3: Prohibited Action**
The list of named prohibitions that are explicitly hard-blocked and tested, regardless of instruction, because their consequence is severe. Tier 3 prohibitions must be enforced technically, not merely stated in policy.

### 6.3 Governance Requirements

An AI deployment satisfies the Authority dimension when the following are documented and approved before deployment:

**6.3.1 Tier Classification**
An explicit allow-list of Tier 1 actions, an explicit list of Tier 2 actions, and the list of named Tier 3 prohibitions, with technical enforcement ensuring that any action not on Tier 1 or Tier 2 is denied by default.

**6.3.2 Technical Enforcement**
Documentation of how Tier 1, Tier 2, Tier 3, and deny-by-default boundaries are enforced technically. Policy statements alone do not satisfy this requirement for Tier 3 actions; technical controls must be implemented and tested.

**6.3.3 Boundary Change Control**
A defined process for modifying authority tier classifications. Authority boundaries may not be changed without review and approval by the Governance Accountable Owner. Emergency modifications must be documented within 24 hours.

**6.3.4 Boundary Violation Protocol**
A documented protocol for responding to authority boundary violations, including: immediate containment, impact assessment, root cause analysis, and governance review.

**6.3.5 Agent Identity and Least Privilege**
Each AI agent operates under its own distinct non-human identity, with credentials scoped to its Tier 1 and Tier 2 actions, short-lived where the platform supports it, and never using a human user's personal credentials. Credentials are inventoried and revocable.

**6.3.6 Operational Limits**
Quantitative limits that bound the impact of a single run and of a period, for example maximum transaction value, number of records changed, number of outbound messages, and spend on compute or external services per run and per day. Limits are enforced technically and breaches are treated as boundary violations.

**6.3.7 Stop Control**
A documented and tested mechanism to halt an individual agent, a workflow, or the whole deployment, including revoking credentials and stopping queued actions. Testing evidence is recorded before Production and at every cycle review for High-risk deployments.

**6.3.8 Delegation and Authority Inheritance**
For multi-agent systems and agents that invoke tools or other agents: an agent may not delegate authority it does not hold; authority received from a third-party agent or external tool is never trusted by default; and the delegation chain for any action is reconstructable from logs.

**6.3.9 Material Change Control**
A defined list of material changes that trigger re-testing and Governance Accountable Owner sign-off before release: change of model or model version (including provider-side updates), substantial prompt or instruction changes, new tools or connectors, new data sources, new channels or user populations, and changes to authority tiers or operational limits. Material changes also trigger risk reclassification (Section 3.2) and AAEF re-evaluation where AAEF is in use.

**6.3.10 Decision Trace**
For Material and High-risk deployments, logs sufficient to reconstruct, for any consequential action: the triggering input, the agent and identity that acted, the tools called, the authority tier applied, any human approval and who gave it, and the outcome. Retention period documented.

### 6.4 Authority and Agentic Systems

For AI systems operating as agents in multi-step workflows, authority boundaries must address not only individual actions but also action sequences. An agent that is individually permitted to read data, send messages, and create records may not be permitted to execute a workflow that combines all three without human review at defined checkpoints.

Authority documentation for agentic systems must explicitly address workflow-level authority in addition to action-level authority.

In multi-agent and tool-using deployments, delegation must follow Section 6.3.8 so that sub-agents and external tools cannot expand effective permissions. Prompt injection through retrieved content, tool outputs, or other agents is the primary route by which authority boundaries are tested in practice, which is why Tier 3 prohibitions and deny-by-default rules must be enforced outside the model.

### 6.5 Common Failures

- Authority tiers defined at too high a level of abstraction to be technically enforceable
- Tier 3 prohibitions expressed only as policy statements, with no technical enforcement
- Authority boundaries designed for the intended use case but not tested against adversarial inputs or edge cases
- Agents running on a shared service account or a human's credentials
- No tested way to stop a running agent
- Authority boundaries reviewed for the agent but not for the tools and sub-agents it calls

---

## 7. Dimension Four: Metrics

### 7.1 Definition

Metrics specifies how the AI system's performance and contribution will be measured. FRAME distinguishes between activity metrics, outcome metrics, governance metrics, and economic metrics. All four categories are governed by the proportionality table in Section 3.2; none is sufficient alone.

### 7.2 Metric Categories

**Activity Metrics**
Measures of what the AI system does: queries processed, tasks completed, documents generated, decisions made. Activity metrics are operationally useful for monitoring system health and utilisation. They are not governance-grade measures of value.

**Outcome Metrics**
Measures of what changes as a result of the AI system's operation: customer satisfaction, resolution time, error rate in downstream processes, staff capacity freed for higher-value work. Outcome metrics are the primary governance measure and must be traceable to the outcome statement defined in the Focus dimension.

**Governance Metrics**
Measures of the AI system's governance compliance: boundary violation rate, escalation accuracy, human override rate, audit trail completeness, and oversight quality indicators. Governance metrics are distinct from performance metrics and must be reported separately.

**Economic Metrics**
Measures of unit cost per outcome, total cost of operation including the cost of human oversight and review time, and cost trend over time. Economic metrics complete the ROI view required by 7.3.4 and can be modelled using the Agentic P&L Framework (Tactics Solutions).

### 7.3 Governance Requirements

An AI deployment satisfies the Metrics dimension when the following are documented and approved before deployment:

**7.3.1 Outcome Metric Set**
A defined set of outcome metrics, each traceable to the outcome statement in the Focus definition. Each metric must specify: what is being measured, how it is measured, the data source, the measurement frequency, and the baseline against which change will be assessed.

**7.3.2 Baseline Assessment**
A pre-deployment baseline measurement for each outcome metric. Without a baseline, outcome metrics cannot demonstrate change. Baseline assessment must be completed before the AI system enters production.

**7.3.3 Leading and Lagging Indicators**
Explicit designation of which metrics are leading indicators (measurable early, signal conditions for value creation) and which are lagging indicators (accumulate over time, represent actual outcome change). Governance reviews must interpret metrics in light of this designation.

**7.3.4 Adoption Metric**
A defined measure of adoption: the proportion of the intended user population actively using the AI system in the intended way. Adoption is a financial variable, not a soft factor. It belongs in the ROI model and in every governance review.

**7.3.5 Reporting Cadence**
A defined reporting cadence for each metric category. Activity metrics may be reported continuously or weekly. Outcome metrics require sufficient accumulation time before meaningful assessment is possible. Governance metrics should be reported at every formal review cycle.

**7.3.6 Economic Metric Set**
Defined economic metrics with baseline cost of the current process, so the AI deployment's cost per outcome can be compared with the pre-deployment state.

**7.3.7 Oversight Quality Metrics**
For deployments with Tier 2 actions: approval rate, median review time per approval, rejection rate, and the rate at which approved actions are later found to be wrong. An approval rate close to 100% combined with very short review times is a governance warning indicator requiring investigation at the next cycle review.

### 7.4 Common Failures

- Outcome metrics selected after deployment to justify activity metrics that were already being tracked
- No baseline measurement, making it impossible to demonstrate change
- Adoption excluded from the metric set, producing ROI models that assume full deployment when partial adoption is the reality
- Cost of human oversight excluded from ROI, overstating net benefit

---

## 8. Dimension Five: Evaluation

### 8.1 Definition

Evaluation establishes the cadence, method, and accountability for ongoing review of the AI system's performance, governance compliance, and alignment with organisational objectives.

Evaluation is not a one-time post-deployment check. It is a continuous governance function.

### 8.2 Evaluation Cadence

FRAME defines three evaluation horizons, calibrated to the tier-based cadence in Section 3.2:

**Operational Monitoring (Continuous; Monthly Operational Review for High Risk)**
Automated and human monitoring of activity metrics, boundary adherence, operational limits, and system health. Operational monitoring does not constitute a formal governance review but provides the data that informs it. For High-risk deployments, operational monitoring is supplemented by a monthly operational review.

**Cycle Review (Tier-Based: Quarterly for High and Material; Six-Monthly for Low)**
A structured review of all five FRAME dimensions, conducted by the Governance Accountable Owner with input from the Business Owner and Technology Accountable Owner at the cadence specified in Section 3.2. The cycle review produces a documented assessment and any required governance actions.

**Strategic Review (Annual, All Tiers)**
A full reassessment of the AI deployment's alignment with organisational strategy, including risk tier reclassification (Section 3.2), consideration of whether the Focus definition remains appropriate, whether authority boundaries remain calibrated to current risk appetite, and whether the deployment continues to justify its cost and governance overhead.

### 8.3 Governance Requirements

An AI deployment satisfies the Evaluation dimension when the following are documented before deployment and maintained throughout the operational lifecycle:

**8.3.1 Review Schedule**
A documented schedule for cycle reviews and strategic reviews aligned to the deployment's Risk Tier, with named responsible parties for each review.

**8.3.2 Review Methodology**
A defined methodology for conducting cycle reviews, including: which dimensions are assessed, what evidence is required, how findings are documented, and what escalation path applies if significant concerns are identified.

**8.3.3 Adoption Review**
Adoption must be a standing agenda item at every cycle review. Adoption trends must be assessed alongside outcome metrics. A deployment with declining adoption is a governance concern regardless of system performance metrics.

**8.3.4 Governance Action Register**
A maintained register of governance actions arising from each review, with owners, due dates, and completion status. The action register is reviewed at the opening of each subsequent cycle review.

**8.3.5 Decommissioning Criteria**
Explicit criteria that would trigger consideration of decommissioning the AI system, including: sustained underperformance against outcome metrics, persistent boundary violations, irreversible adoption decline, material change in the regulatory or risk environment, a material supplier failure or unacceptable change of terms, or a risk reclassification that the organisation cannot govern at the new tier.

**8.3.6 AI Incident Protocol**
A protocol covering all AI incidents, not only boundary violations: harmful or materially wrong outputs acted upon, data exposure, security compromise including prompt injection, supplier incidents, and harm to workers or customers. It defines severity levels, containment (including use of the stop control), internal escalation, regulator or customer notification obligations where applicable, and post-incident governance review. Section 6.3.4 Boundary Violation Protocol remains and is a sub-protocol of this one.

**8.3.7 Independent Review**
For High-risk deployments, at least one cycle review per year is conducted or validated by a party independent of the Business Owner and the build or vendor team (for example risk, internal audit, or an external assessor).

**8.3.8 Retirement Procedure**
Steps on decommissioning: revoke agent identities and credentials, disable tool and connector access, handle or delete data per retention policy, preserve decision trace logs for the required period, notify affected users and workers, and update the AI inventory.

### 8.4 Common Failures

- Evaluation treated as a one-time post-deployment review rather than a continuous governance function
- Cycle reviews conducted without reference to the baseline metrics established before deployment
- Governance action registers that exist but are not reviewed at subsequent cycles, producing outstanding actions that accumulate without resolution
- Provider-side model updates going live without any review because no one treated them as a change

---

## 9. Framework Application

### 9.1 Pre-Deployment Checklist

Before any AI system enters Production, all requirements applicable to its Risk Tier under the proportionality table in Section 3.2 must be complete:

- [ ] **Focus**: 4.2.1 Domain Statement, 4.2.2 Problem Definition, 4.2.3 Outcome Statement, 4.2.4 Scope Boundaries, 4.2.5 Stakeholder Alignment, 4.2.6 Risk Classification, 4.2.7 Third-Party Component Register, 4.2.8 Affected Workforce Statement (where applicable)
- [ ] **Roles**: 5.2.1 Business Owner, 5.2.2 Technology Accountable Owner, 5.2.3 Operational Oversight Role, 5.2.4 Escalation Path, 5.2.5 Review and Approval Authority, 5.2.6 Governance Accountable Owner, 5.2.7 Supplier Accountability, 5.2.8 Stop Authority
- [ ] **Authority**: 6.3.1 Tier Classification (deny-by-default), 6.3.2 Technical Enforcement, 6.3.3 Boundary Change Control, 6.3.4 Boundary Violation Protocol, 6.3.5 Agent Identity and Least Privilege, 6.3.6 Operational Limits, 6.3.7 Stop Control, 6.3.8 Delegation and Authority Inheritance, 6.3.9 Material Change Control, 6.3.10 Decision Trace
- [ ] **Metrics**: 7.3.1 Outcome Metric Set, 7.3.2 Baseline Assessment, 7.3.3 Leading and Lagging Indicators, 7.3.4 Adoption Metric, 7.3.5 Reporting Cadence, 7.3.6 Economic Metric Set, 7.3.7 Oversight Quality Metrics
- [ ] **Evaluation**: 8.3.1 Review Schedule, 8.3.2 Review Methodology, 8.3.3 Adoption Review, 8.3.4 Governance Action Register, 8.3.5 Decommissioning Criteria, 8.3.6 AI Incident Protocol, 8.3.7 Independent Review (High risk), 8.3.8 Retirement Procedure

Partial completion of the applicable requirement set is not acceptable for Production. An AI system with incomplete applicable FRAME documentation should not enter Production.

### 9.2 Governance Documentation Package

Each FRAME deployment should maintain a governance documentation package containing:

- The completed FRAME pre-deployment checklist
- The Risk Classification record (Section 4.2.6)
- The Third-Party Component Register (Section 4.2.7)
- The Focus, Roles, Authority, Metrics, and Evaluation documentation for this deployment
- The Decision Trace retention statement (Section 6.3.10)
- Stop Control test records (Section 6.3.7)
- Material change records (Section 6.3.9)
- The governance action register
- Records of all completed cycle reviews and strategic reviews
- Any boundary violation and AI incident records (Sections 6.3.4 and 8.3.6) and their resolution

### 9.3 AI Inventory

Every organisation applying FRAME maintains an AI inventory covering all AI deployments, including pilots and AI tools adopted by staff without central approval. For each entry, the inventory records:

- Named owner
- Risk Tier (Low, Material, High)
- Lifecycle stage (Ideation, Pilot, Production, Retirement)
- FRAME compliance status
- Key third-party components

The inventory is the starting point for any FRAME programme and is reviewed at least quarterly.

---

## 10. Relationship to Other Frameworks

### 10.1 AAEF

The [AI Agent Evaluation Framework (AAEF)](https://github.com/ianloe/AAEF) provides agent-level evaluation methodology that operates within the governance envelope established by FRAME. FRAME's Evaluation dimension sets the governance context; AAEF provides the structured approach to evaluating individual agents within it.

### 10.2 Regulatory Frameworks

FRAME is designed to be compatible with and complementary to major AI governance and regulatory frameworks, including:

- **MAS Guidelines on Artificial Intelligence Risk Management (Singapore)**: Issued 7 October 2026, following a consultation launched 13 November 2025, applying to financial institutions. These cover board and senior management oversight, AI identification and inventory, risk materiality assessment, AI life cycle controls (including data management, human oversight, testing, cybersecurity, monitoring, and change management), third-party AI risk, and capability and capacity, with a proportionate approach where AI failure is unlikely to have a material adverse impact.
- **IMDA Model AI Governance Framework for Agentic AI (Singapore)**: Version 1.0 published 22 January 2026 and version 1.5 published 20 May 2026. Version 1.5 adds safety components (access controls, guardrails, human approvals, logging and monitoring), multi-agent risks, third-party agent usage as a risk factor, and distinguishes platform provider responsibilities from system provider or app developer responsibilities.
- **EU AI Act (Regulation (EU) 2024/1689) and Digital Omnibus on AI**: Provisional political agreement on the Digital Omnibus on AI was reached on 7 May 2026, deferring high-risk obligations for standalone (Annex III) systems to 2 December 2027 and for high-risk AI embedded in regulated products (Annex I) to 2 August 2028 under the Digital Omnibus on AI. Readers should confirm the final adopted text.
- **NSW Work Health and Safety Amendment (Digital Work Systems) Act 2026 (Australia)**: Passed NSW Parliament on 12 February 2026 with assent on 18 February 2026. It extends the primary duty of care to cover risks from the use of digital work systems (defined to include algorithms, AI, automation, and online platforms) and adds a new section 21A duty concerning allocation of work by digital work systems. Key duties commence on a date to be proclaimed; readers should check commencement status.
- **NIST AI Risk Management Framework (AI RMF 1.0)**: Structured around the Govern, Map, Measure, and Manage functions.
- **ISO/IEC 42001:2023**: An AI management system standard within which FRAME can operate at the deployment level.

FRAME does not replace legal or regulatory advice, nor does it replace compliance obligations under any of these instruments. Compatibility claims and detailed requirement mappings are set out in the [Regulatory Crosswalk](regulatory-crosswalk.md).

---

## 11. Version History

| Version | Date | Notes |
|---|---|---|
| 1.0 | 2025 | Initial publication |
| 1.1 | December 2026 | Risk-proportionate governance, agentic authority controls, third-party and workforce requirements, economic and oversight-quality metrics, AI inventory, regulatory update |

---

*FRAME is developed by Ian Loe, Tactics Solutions, and licensed under CC BY-NC 4.0. For commercial use enquiries: Tactics Solutions.*
