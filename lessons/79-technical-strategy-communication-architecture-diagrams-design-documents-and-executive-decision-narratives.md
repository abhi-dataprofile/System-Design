# Technical strategy communication, architecture diagrams, design documents, and executive decision narratives

A technically correct architecture can still fail if nobody can review it, fund it, operate it, or explain it.

Different stakeholders need different views:

- engineers need boundaries, contracts, failure behavior, and implementation constraints;
- security and compliance need trust boundaries, data classification, controls, and evidence;
- operators need ownership, telemetry, recovery, and escalation paths;
- product and domain leaders need workflow effects, assumptions, adoption, and measurable outcomes;
- executives need the decision, alternatives, value, exposure, cost, timing, and reversibility.

Trying to satisfy everyone with one giant diagram or a long document usually produces information without understanding. Technical strategy communication is therefore part of system design, not decoration added after the design is complete.

## Mental model: one artifact, one audience, one decision question

Treat communication as an interface between the architecture and a stakeholder.

A useful artifact has five properties:

1. **Audience** — who must understand or decide?
2. **Question** — what exact question must it answer?
3. **View** — which facts are necessary for that question?
4. **Decision** — what should the reader approve, challenge, implement, or monitor?
5. **Evidence** — what assumptions, measurements, and uncertainties support the claim?

The same system may need several views because structure, behavior, deployment, data movement, and business commitment are different questions.

> A diagram compresses a model; a design document preserves reasoning; an executive narrative enables a decision.

Communication is lossy compression. Removing detail is necessary, but removing the wrong detail creates false confidence. Preserve the facts that change the decision:

- authority and ownership;
- trust and tenant boundaries;
- synchronous versus asynchronous behavior;
- data classification and retention;
- failure and recovery paths;
- dependencies and transition states;
- cost and capacity assumptions;
- uncertainty and evidence;
- the requested commitment.

## When to use this component

Use an explicit communication package when:

- a change crosses team, system, vendor, or trust boundaries;
- a design has meaningful security, privacy, reliability, cost, or migration risk;
- leaders must choose among alternatives or fund a staged investment;
- a Forward Deployed Engineer must align customer operators, subject-matter experts, platform teams, and executives;
- an AI workflow can influence people, money, compliance, safety, or external records;
- implementation will outlive the original designer;
- reviewers are repeatedly debating different interpretations of the same design;
- a production incident reveals that the actual architecture is not commonly understood.

A small, reversible change inside one owned component may need only a short pull-request note. Documentation effort should be proportional to blast radius, irreversibility, uncertainty, and coordination cost.

## Start with the decision, not the drawing tool

Before drawing, write a one-sentence brief:

> For **[audience]**, explain **[question]** so they can **[decision/action]**, using **[evidence]**, while making **[risk/uncertainty]** visible.

Examples:

- For the platform team, show which service owns project identity so it can approve API and event contracts.
- For security, show where payroll and patient data cross trust boundaries so it can validate controls.
- For operations, show degraded modes and recovery ownership so it can approve production readiness.
- For executives, compare a staged integration with a multi-year suite commitment so they can authorize the next bounded investment.

If the brief contains several unrelated questions, create separate views.

## Architecture views: choose the diagram for the question

| View | Primary question | Show | Do not overload it with |
| --- | --- | --- | --- |
| System context | Who uses the system, and what external systems surround it? | People, system of interest, external systems, major relationships | Internal services, schemas, every protocol |
| Container/service | What are the major deployable or data-store boundaries? | Applications, services, stores, ownership, major protocols | Classes, every endpoint, every table |
| Component | How is one service internally divided? | Responsibilities, internal interfaces, important dependencies | The entire enterprise |
| Sequence | What happens over time for one scenario? | Calls, events, retries, timeouts, alternate and failure paths | Static ownership details unrelated to the scenario |
| Data flow | Where does classified data originate, move, transform, and persist? | Sources, sinks, transformations, boundaries, retention | Generic service detail with no data meaning |
| Deployment | Where does software run, and what failure or network boundaries exist? | Regions, zones, clusters, networks, managed services, replicas | Business workflow detail |
| State machine | Which states and transitions govern a durable entity or workflow? | States, commands/events, guards, terminal and recovery states | Infrastructure topology |
| Transition-state | How does current architecture become target architecture safely? | Current/next/target states, coexistence, authority, gates, retirement | A date-only project plan |
| Decision/benefit map | Why is this change funded, and how does capability create value? | Objectives, capabilities, outcomes, measures, guardrails | Low-level implementation detail |

### The abstraction ladder

Move from broad to narrow:

1. **Context** — people and surrounding systems.
2. **Containers/services** — major runtime and storage boundaries.
3. **Components** — internals only where a decision requires them.
4. **Code or schema detail** — normally kept in implementation documentation.

A frequent failure is mixing all four levels in one drawing. The result looks detailed but does not reveal which boundaries matter.

### A small notation contract

Every diagram should include:

- a title phrased as the question or scenario;
- scope and abstraction level;
- legend for colors, lines, and shapes;
- arrows with direction and meaning;
- named boundaries and owners;
- a version or “as of” date;
- whether it describes current, proposed, or transition state;
- links to the governing design decision or document.

Use visual semantics consistently. For example:

- solid arrow: synchronous request;
- dashed arrow: asynchronous event;
- red boundary: restricted-data or trust boundary;
- cylinder: persistent store;
- gray element: existing system;
- blue element: proposed system.

Color must not be the only carrier of meaning; labels and line styles should still work in grayscale and for readers with color-vision differences.

## Diagram truthfulness

A diagram is a claim about the system. Mark the epistemic status of that claim:

| Status | Meaning |
| --- | --- |
| Observed | Verified from runtime, configuration, traffic, or owner confirmation |
| Documented | Present in a source document but not independently verified |
| Proposed | Intended future behavior |
| Assumed | Needed for reasoning but awaiting validation |
| Unknown | Important gap that could change the decision |

This is especially important during FDE discovery. A polished customer architecture drawn from one interview can be more dangerous than a rough diagram that labels uncertainty honestly.

Maintain a short verification table:

| Claim | Status | Evidence/owner | Validation date | Consequence if wrong |
| --- | --- | --- | --- | --- |
| ERP is authoritative for vendor identity | Documented | Finance process owner | 2026-12-12 | Duplicate or misjoined vendors |
| Schedule updates arrive every 15 minutes | Assumed | Integration owner pending | — | Risk alerts may be stale |
| AI cannot write to source systems | Proposed control | Security review pending | — | Approval model and blast radius change |

## Show normal, degraded, and recovery behavior

A happy-path sequence is not enough for a production design. For an important scenario, show at least:

- success path;
- timeout or unavailable dependency;
- duplicate request or replay;
- stale or conflicting data;
- authorization denial;
- partial completion;
- retry ownership and budget;
- reconciliation or compensation;
- user-visible state;
- escalation and recovery owner.

Do not draw “the cloud” or “AI” as a magic box. Name the responsibility, contract, source authority, and failure behavior.

## The design document: a durable review contract

A design document is not a transcript of everything the author learned. It is a bounded contract for review, implementation, operation, and future change.

A strong structure is:

### 1. Header

- title and status: draft, under review, accepted, superseded;
- author, owners, reviewers, and decision authority;
- created, last updated, and review deadline;
- links to related decisions, diagrams, incidents, research, and tickets.

### 2. Executive summary and requested decision

In a few paragraphs:

- the problem and why it matters now;
- the recommendation;
- the decision requested;
- expected value and principal risks;
- the smallest credible next commitment.

A reader should understand the choice without reading the rest.

### 3. Context and current state

Describe:

- users and workflows;
- current systems and authoritative sources;
- pain or constraint supported by evidence;
- relevant incidents, costs, delays, or compliance requirements;
- assumptions and unknowns.

Distinguish facts from interpretations. “The dashboard is slow” is weak. “The project-cost view has a measured p95 of 18 seconds during Monday payroll close” is reviewable.

### 4. Goals, non-goals, and success measures

Goals bound what the design must accomplish. Non-goals prevent reviewers from assuming a broader commitment.

Success measures should include:

- user or business outcome;
- technical service level;
- adoption or workflow leading indicator;
- security, safety, or quality guardrail;
- cost or capacity boundary.

For AI, include evaluation quality, abstention behavior, citation or grounding requirements, human-review load, harmful-action rate, and rollback triggers—not only model accuracy.

### 5. Requirements and quality-attribute scenarios

Record functional requirements and scenarios for:

- latency and throughput;
- availability and graceful degradation;
- consistency and freshness;
- security, privacy, and auditability;
- operability and recovery;
- cost and elasticity;
- evolvability and vendor exit.

Make workloads explicit: tenants, active users, request rates, data volume, growth, payload size, read/write ratio, burst pattern, retention, and business calendar.

### 6. Proposed design

Explain:

- boundaries and ownership;
- APIs, events, schemas, and idempotency;
- source authority and derived views;
- authentication, authorization, and tenant isolation;
- data lifecycle and classification;
- failure containment and degraded modes;
- telemetry, SLOs, alerts, runbooks, and recovery;
- cost model and capacity assumptions;
- AI model, retrieval, tool, memory, and evaluation boundaries where applicable.

Use linked diagrams, but repeat the decisive point in prose. A document should remain understandable when a diagram is unavailable or outdated.

### 7. Alternatives and tradeoffs

For each credible alternative, state:

- what it optimizes;
- what it sacrifices;
- assumptions under which it becomes preferable;
- lifecycle and switching cost;
- reversibility;
- reason for rejection or deferral.

Avoid a straw-man alternative that makes the recommendation appear inevitable.

### 8. Security, privacy, safety, and compliance

Include:

- trust boundaries;
- threat model and abuse cases;
- least privilege;
- secrets and key management;
- data minimization, residency, retention, deletion, and audit;
- sensitive output controls;
- human approval and separation of duties;
- incident response and evidence.

For healthcare operations, identify whether protected health information is present and ensure access, disclosure, and retention controls follow the applicable organization’s legal and compliance guidance. A technical document does not replace legal review.

### 9. Migration and rollout

Specify:

- transition states and source authority in each;
- backfill, dual-read, dual-write, shadow, canary, or cohort strategy;
- compatibility and schema evolution;
- validation and reconciliation;
- entry and exit criteria;
- rollback, forward recovery, containment, or stop path;
- retirement of temporary paths and debt.

### 10. Operations and ownership

Name:

- service and data owners;
- on-call and business escalation;
- dashboards, alerts, and runbooks;
- support hours and vendor responsibilities;
- backup and restore testing;
- reconciliation and audit routines;
- capacity and cost review cadence.

“Operations will monitor it” is not an ownership model.

### 11. Risks, assumptions, open questions, and decisions

Keep four separate registers:

| Register | Meaning | Required treatment |
| --- | --- | --- |
| Risk | A possible adverse outcome | Probability/impact, mitigation, owner, trigger |
| Assumption | A proposition currently treated as true | Evidence plan and validation date |
| Open question | Information still needed | Owner and deadline |
| Decision | A resolved choice | Rationale, approver, date, consequences |

This prevents an unresolved assumption from silently becoming architecture.

### 12. Decision log

Record important choices as Architecture Decision Records or an equivalent lightweight format:

- context;
- decision;
- alternatives;
- consequences;
- status;
- superseding decision when changed.

A design document explains a coherent proposal. A decision record preserves one durable choice. They complement rather than replace one another.

## Review mechanics: optimize for decision latency

A good document can still fail in a bad review process.

Use this sequence:

1. **Pre-wire** domain, platform, security, data, and operations owners on facts and constraints.
2. **Publish asynchronously** with a review deadline and named decision authority.
3. **Require specific comments** tied to requirements, risks, or alternatives.
4. **Resolve factual disagreements** before preference debates.
5. **Hold a meeting only for unresolved decisions**, not a page-by-page presentation.
6. **Record decisions and dissent** with owners and dates.
7. **Update the canonical artifact** and mark superseded versions.
8. **Test the architecture against reality** after implementation.

Separate four review modes:

- correctness: does the design work?
- risk: can it fail safely?
- feasibility: can the organization build and operate it?
- commitment: should the organization fund and prioritize it now?

Mixing these modes causes circular debate.

## Executive decision narrative

An executive narrative is not the technical document shortened by deleting pages. It uses a different frame.

Lead with:

1. **Decision required** — one clear sentence.
2. **Why now** — business trigger, risk, deadline, or opportunity.
3. **Current consequence** — measured cost, delay, exposure, or constraint.
4. **Recommendation** — capability and operating change, not product jargon.
5. **Alternatives** — including continue-current-state.
6. **Investment and dependencies** — money, people, vendors, data, and organizational change.
7. **Benefits and evidence plan** — baseline, leading indicators, outcomes, guardrails.
8. **Risk and reversibility** — downside, containment, and exit.
9. **Next gate** — the smallest approval needed now.

### A decision table executives can scan

| Option | Time to evidence | Commitment | Main benefit | Main exposure | Exit |
| --- | --- | --- | --- | --- | --- |
| Continue current process | Immediate | Low | No migration | Ongoing delay and fragmented control | Replace later |
| Bounded read-only pilot | Weeks | Low–medium | Tests data and workflow value | Integration and adoption uncertainty | Stop cohort; retain source systems |
| Enterprise suite commitment | Months | High | Broader standardization | Lock-in, migration, and adoption risk | Contract/export dependent |

Do not present false precision. Use ranges, assumptions, and sensitivity when cost or benefits are uncertain.

### Translate without distorting

| Technical fact | Executive meaning |
| --- | --- |
| No canonical project identity | Reports and AI can join the wrong records, weakening trust |
| Dual writes without reconciliation | Financial or operational records can silently disagree |
| Provider-specific model interface | Switching cost and outage exposure increase |
| No tenant-scoped authorization tests | One customer may see another customer’s data |
| No evaluation gate before model release | Quality or safety can regress without detection |
| Single-region deployment | A regional failure may stop the service until recovery |
| Human approval for high-impact actions | Automation is slower but contains financial and safety risk |

Translation should preserve consequence and uncertainty, not hide technical risk behind “digital transformation.”

## Traceability: connect strategy to implementation and evidence

Maintain a thin chain:

> business objective → capability → requirement → architecture decision → implementation → control/test → telemetry → realized outcome

Give important requirements stable identifiers. Reference them from diagrams, decisions, tests, dashboards, and rollout gates.

Example:

| ID | Requirement | Decision | Verification | Runtime evidence |
| --- | --- | --- | --- | --- |
| SEC-03 | A user may access only assigned projects | Central policy enforcement with project-scoped claims | Cross-project authorization tests | Denial and policy-decision logs |
| REL-07 | Duplicate cost events must not double-count | Event identity plus idempotent projection | Replay test | Duplicate suppression metric |
| AI-04 | Unsupported answers must abstain | Retrieval evidence threshold and response policy | Evaluation suite | Abstention and citation-quality dashboard |

Traceability is not bureaucracy when it lets a reviewer see whether a promise became an enforced property.

## Documentation as a living control

Documents decay because systems change. Assign:

- an owner;
- review triggers;
- freshness indicator;
- automated checks where possible;
- a supersession and archival rule.

Review triggers include:

- new external system or data class;
- ownership or authority change;
- new region or tenant model;
- material traffic or cost change;
- security incident;
- AI model, tool, retrieval, or autonomy change;
- migration to a new transition state.

Prefer architecture-as-code or generated inventory for facts that machines know: deployments, dependencies, schemas, policies, and SLO configuration. Preserve human-authored explanation for intent, tradeoffs, and consequences.

Do not confuse generated accuracy with communicated understanding. A complete dependency graph can still be unusable without scope and interpretation.

## Tradeoffs

| Choice | Benefit | Cost or risk | Prefer when |
| --- | --- | --- | --- |
| One comprehensive document | Single canonical package | Slow review; many audiences; fast staleness | High-impact decision needs a shared record |
| Several audience-specific views | Better comprehension | Duplication and consistency work | Stakeholders ask materially different questions |
| Detailed diagrams | Useful implementation precision | Visual overload and rapid decay | Detail changes a current decision |
| Minimal diagrams | Fast and readable | Hidden failure or ownership details | Scope is small and linked detail exists elsewhere |
| Live collaborative workshop | Rapid discovery | Groupthink, missing voices, weak record | Facts and workflow are still emerging |
| Asynchronous RFC review | Thoughtful, durable feedback | Can stall without owners and deadline | Proposal is mature enough to critique |
| Standard notation | Shared language | Learning cost and false rigor | Many teams maintain and review artifacts |
| Informal notation | Accessible and quick | Ambiguity | Small audience and a clear legend |
| Full certainty before communication | Fewer visible unknowns | Decision delay and concealed discovery risk | Irreversible commitment genuinely requires it |
| Explicit assumptions and ranges | Faster learning and honest risk | Feels less polished | Uncertainty is material and testable |

The goal is not maximum documentation. It is sufficient shared understanding for the next safe decision.

## Failure modes

### The mega-diagram

Everything appears on one canvas: users, services, tables, queues, networks, vendors, and workflows. No reader can identify the important boundary.

**Correction:** split by question and abstraction level; link views through stable element names.

### Boxes without semantics

Arrows have no direction, protocol, data, cadence, or trust meaning.

**Correction:** label important relationships and provide a legend.

### Happy-path architecture

The design omits timeouts, duplicates, partial completion, degraded modes, and reconciliation.

**Correction:** pair structural views with failure-aware sequences and state machines.

### Proposed state presented as current truth

Reviewers assume controls or integrations already exist.

**Correction:** label current, transition, and target state; mark observed, documented, assumed, and proposed claims.

### Documentation as persuasion

Alternatives are weak, risks are hidden, and metrics are chosen to favor the proposal.

**Correction:** state disconfirming evidence, stop criteria, credible alternatives, and decision authority.

### Technical dump for executives

A presentation lists products and protocols but never states the requested decision or business consequence.

**Correction:** lead with decision, why now, options, value, exposure, commitment, evidence, and next gate.

### Executive promise disconnected from engineering

Leadership approves “real-time AI insights,” while the design tolerates daily source exports and has no evaluation or ownership model.

**Correction:** trace claims to requirements, architecture decisions, tests, and runtime measures.

### Stale canonical document

Teams trust an obsolete diagram after ownership, source authority, or deployment changed.

**Correction:** assign an owner and review trigger; date artifacts and archive superseded versions.

### Review by attendance

A crowded meeting is treated as approval even though decision authority, objections, and owners are unclear.

**Correction:** name approvers, reviewers, deadlines, unresolved issues, and recorded decisions.

### AI anthropomorphism

The design says “the agent decides” without identifying model, policy, evidence, tools, permission, state, or human responsibility.

**Correction:** decompose inference, retrieval, policy, tool execution, approval, audit, and recovery boundaries.

## Concrete construction example: project-intelligence decision package

A construction company wants an AI project-intelligence capability across ERP financials, project management, schedules, payroll, estimating, and documents.

The request sounds simple:

> Give leadership one place to ask which projects are at risk and let project teams act sooner.

The design team discovers:

- project identifiers differ across systems;
- ERP owns posted cost, while project management contains commitments and forecasts;
- schedules are sometimes updated weekly and sometimes only before owner meetings;
- payroll and certified-payroll data have narrower access;
- documents include sensitive contracts and change-order discussions;
- project managers calculate forecast risk differently;
- leaders want “real time,” but source freshness and ownership are not standardized.

### Communication package

#### 1. Context view for discovery and leadership

Show:

- executives, project managers, estimators, finance, payroll, and field leaders;
- the project-intelligence system;
- ERP, project management, scheduling, estimating, payroll, identity provider, and document storage;
- which interactions are read-only, proposed actions, or approved writes.

Purpose: agree on scope, users, surrounding systems, and major trust relationships.

#### 2. Data-authority and flow view for data, finance, and security

Show:

- canonical project, vendor, employee, cost-code, and contract identities;
- authoritative source by field;
- ingestion method and freshness;
- restricted data boundaries;
- transformations, lineage, retention, deletion, and derived metrics;
- reconciliation and quarantine.

Purpose: prevent a polished dashboard or AI answer from hiding conflicting semantics.

#### 3. Failure-aware sequence for one use case

Scenario: “Explain why Project A’s forecast margin deteriorated.”

1. User authenticates and receives project-scoped authorization.
2. Query service retrieves the governed project snapshot and freshness metadata.
3. Retrieval selects cited schedule, cost, commitment, and approved change records.
4. Policy removes inaccessible payroll or document content.
5. Model produces a cited explanation or abstains.
6. Evaluation and policy checks validate required evidence and output constraints.
7. Response shows sources, timestamps, assumptions, and unresolved conflicts.
8. Feedback is captured without silently rewriting authoritative records.

Alternate paths show stale schedules, unavailable ERP, conflicting cost codes, insufficient evidence, authorization denial, provider timeout, and safe fallback.

Purpose: review behavior rather than merely boxes.

#### 4. Deployment and operations view

Show:

- tenant and network boundaries;
- application, workflow, model gateway, data stores, and queues;
- secrets, logs, audit store, monitoring, backups, and recovery;
- external provider boundaries;
- region and availability assumptions;
- service and escalation owners.

Purpose: approve production readiness and incident responsibility.

#### 5. Transition-state roadmap

- State 0: inventory sources, owners, identities, freshness, and baseline workflow.
- State 1: governed read models and reconciliation; no AI.
- State 2: shadow risk signals evaluated against historical and expert review.
- State 3: read-only, cited assistant for a bounded project cohort.
- State 4: proposed tasks require human approval; no source-system write.
- State 5: narrowly scoped write-back with idempotency, separation of duties, and reconciliation.
- State 6: expand only when quality, adoption, operational readiness, and financial benefit pass gates.

Purpose: show that the target is not one irreversible launch.

### Design-document recommendation

Recommend State 1 through State 3 as the current decision:

- establish project identity and governed authority;
- measure data freshness and reconciliation;
- create an offline and shadow evaluation set;
- pilot cited, read-only explanations with five representative projects;
- prohibit payroll disclosure and source-system writes;
- measure time-to-investigate, citation correctness, abstention quality, weekly active use, reviewer effort, and unsafe disclosure;
- stop or redesign if authoritative sources cannot be reconciled or the assistant increases decision time.

Alternatives:

1. Continue manual dashboards and meetings.
2. Buy a suite and migrate workflows immediately.
3. Build a full autonomous project agent.
4. Compose a governed read layer with a bounded AI interface.

The composed, staged option is recommended because it tests semantic and workflow value before high switching cost or action authority.

### Executive narrative

**Decision requested:** fund a bounded twelve-week foundation and read-only pilot, not an enterprise AI rollout.

**Why now:** leaders lack a consistent cross-system project view, but current identity, freshness, and metric differences make a broad AI commitment unsafe.

**Expected evidence:** whether governed cross-system views reduce investigation time and whether cited explanations are trusted and used.

**Principal risk:** poor source discipline may make the AI appear inconsistent; this is also valuable evidence that broader automation should wait.

**Commitment boundary:** five projects, approved roles, read-only access, explicit data exclusions, capped provider spend, and no multi-year platform contract.

**Next gate:** approve expansion only if source reconciliation, quality guardrails, user adoption, operational ownership, and measurable workflow benefit pass.

## Healthcare operations variation

Consider a hospital operations system that predicts discharge barriers and coordinates pharmacy, transport, case management, and follow-up.

The same communication discipline applies, with greater privacy and safety consequences:

- context view separates clinicians, case managers, operations staff, patients, EHR, pharmacy, transport, and external partners;
- data-flow view identifies protected health information, minimum necessary access, retention, disclosure, and audit;
- sequence view shows prediction, supporting evidence, clinician review, task proposal, approval, and correction;
- state machine shows pending, accepted, rejected, expired, completed, reconciled, and escalated tasks;
- deployment view shows trust boundaries, provider dependencies, downtime behavior, and recovery;
- executive narrative distinguishes workflow-assistance evidence from any claim of clinical effectiveness.

A read-only shadow phase can test whether the system identifies operational barriers without changing care. Human review, role-scoped access, auditability, safe downtime procedures, and clinical governance remain explicit. The design must not imply that an operational model independently makes clinical decisions unless that responsibility and its regulatory pathway have actually been established.

## Interview prompt

> You are the Forward Deployed Engineer for a multi-tenant construction platform. Executives want an AI project-risk assistant in one quarter. Engineering wants a detailed design; security is concerned about payroll and contract data; project managers distrust stale schedules; finance wants a business case. Explain how you would communicate the technical strategy and obtain a safe, reviewable decision.

## Worked answer

I would begin by clarifying the decision rather than immediately drawing the target architecture. The immediate decision is whether to fund a bounded foundation and read-only pilot, not whether to approve autonomous enterprise-wide AI.

I would identify audiences and their questions:

- executives: value, options, cost, exposure, reversibility, and the next commitment;
- project and finance leaders: source authority, workflow fit, freshness, and success measures;
- engineering: service, API, event, schema, and ownership boundaries;
- security: tenant isolation, payroll and contract classification, least privilege, audit, retention, and provider boundaries;
- operations: SLOs, degraded modes, reconciliation, incident ownership, and recovery.

I would create several linked views rather than one mega-diagram:

1. a context diagram showing users, the platform, identity, ERP, project management, scheduling, payroll, estimating, and documents;
2. a data-authority and flow diagram showing canonical project identities, field-level authority, freshness, restricted data, transformations, and reconciliation;
3. a failure-aware sequence for one project-risk explanation, including stale data, conflict, denial, timeout, abstention, and safe fallback;
4. a deployment view showing tenant, network, provider, logging, audit, backup, and recovery boundaries;
5. a transition-state view from governed read models to shadow evaluation, a bounded cited pilot, approved task proposals, and only later controlled writes.

Every diagram would state its audience, question, abstraction level, current/proposed status, legend, owner, and date. Assumptions such as schedule freshness would be visibly marked and assigned for validation.

The design document would lead with the requested decision and include current-state evidence, goals and non-goals, quality scenarios, workloads, proposed boundaries, credible alternatives, security and privacy, AI evaluation, cost assumptions, rollout, operations, risks, open questions, and a decision log. Important requirements would be traceable to tests and runtime measures.

I would recommend a five-project, read-only cohort. The pilot would require canonical identity, governed source authority, citations and timestamps, project-scoped authorization, sensitive-data exclusion, offline and shadow evaluation, abstention, provider fallback, audit, and named service and business owners. It would prohibit source-system writes.

The executive narrative would compare continuing the current process, a bounded composed pilot, and a broad suite commitment. I would ask for only the smallest investment needed to learn whether the governed view and cited explanations reduce investigation time without violating quality or access guardrails.

The next gate would require reconciliation quality, citation and abstention thresholds, acceptable reviewer load, active use, measurable investigation-time improvement, operational readiness, and a credible owner. Failure to meet those thresholds would trigger hold, redesign, or stop—not automatic expansion.

**One-line conclusion:** communicate architecture as linked, audience-specific evidence for a bounded decision—show structure, behavior, authority, failure, value, uncertainty, and the next safe commitment without pretending that one diagram serves everyone.

## Exercise

Create a review package for adding AI-assisted change-order risk detection to a construction platform:

1. Write the one-sentence communication brief for executives, engineering, security, and project operations.
2. Choose four diagram views and state the decision question each answers.
3. List five claims and label each observed, documented, proposed, assumed, or unknown.
4. Write the design document’s requested decision, goals, non-goals, alternatives, and rollout gates.
5. Produce a nine-line executive narrative ending with the smallest approval needed now.
6. Trace three requirements from objective to decision, test, telemetry, and business outcome.

## References

- [C4 model — core diagrams](https://c4model.com/diagrams)
- [arc42 architecture documentation template](https://docs.arc42.org/)
- [Architecture Decision Records](https://adr.github.io/)
- [Mermaid documentation](https://mermaid.js.org/intro/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process)
