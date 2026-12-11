# Architecture roadmaps, transition states, dependency-aware sequencing, and benefits realization

A target architecture is not a delivery plan. It describes a desirable future structure, but it does not explain:

- how the organization moves from current to target state;
- which capabilities must exist first;
- where old and new systems coexist;
- which system is authoritative during each step;
- how users and data migrate;
- what temporary complexity is introduced;
- what evidence permits the next transition;
- when benefits should appear;
- what should be stopped if the expected value does not materialize.

A credible architecture roadmap is a sequence of operable transition states. Each state must be safe enough to run, valuable enough to justify, and explicit about the temporary debt it creates.

## Mental model: roadmap the states, not the projects

Think of a roadmap as a directed graph:

- **nodes** are coherent operating states;
- **edges** are migrations or capability changes;
- **guards** are evidence, dependencies, and risk conditions;
- **outputs** are measurable business and technical outcomes;
- **exit paths** are rollback, forward recovery, containment, pivot, or stop.

A roadmap is not merely:

> Q1 data platform, Q2 AI, Q3 automation.

It should say:

> After source ownership, project identity, and freshness controls are proven, a read-only risk service will serve a bounded cohort. ERP and project systems remain authoritative. The next state is allowed only when access, data coverage, user outcome, support, and unit-cost evidence meet declared criteria.

The target architecture can remain stable while the path changes as evidence arrives.

**Core rule:** every roadmap step must be an operable state with declared authority, ownership, dependencies, evidence, benefit, and exit.

## When to use architecture roadmaps

Use a formal roadmap for:

- legacy modernization;
- cloud or platform migration;
- system-of-record replacement;
- data-platform and semantic-governance programs;
- mergers and application consolidation;
- identity or security transformation;
- enterprise SaaS rollout;
- production AI and agentic automation;
- multi-team capabilities;
- regulatory or vendor end-of-support deadlines;
- FDE pilots that must become durable internal products.

Use a lightweight transition note for small, reversible changes. Roadmap ceremony should match the cost of coordination and failure.

## Current, transition, and target states

### Current state

Document reality, not the official diagram:

- business capabilities and workflows;
- authoritative data and field ownership;
- users, roles, and manual steps;
- applications, jobs, files, spreadsheets, APIs, and vendors;
- operational ownership and support;
- costs and contracts;
- quality, incidents, risks, and technical debt;
- observed dependencies;
- constraints and deadlines.

Unknowns are part of the current state.

### Target state

Describe:

- desired business capability and outcome;
- domain and data boundaries;
- services, platforms, and vendor roles;
- identity and authorization;
- reliability and recovery;
- operating and team ownership;
- cost model;
- AI authority and human control;
- retirement and exit posture.

Avoid over-specifying implementation details that should remain reversible.

### Transition state

A transition state is a temporary but supportable architecture. It may contain:

- old and new systems;
- adapters and anti-corruption layers;
- data replication and reconciliation;
- shadow paths;
- duplicate support procedures;
- cohort routing;
- temporary exceptions;
- manual controls;
- changed authority by entity or workflow stage.

Temporary does not mean ungoverned. A transition state may last longer than planned.

## State specification

For each state record:

- business capabilities available;
- users/cohorts included and excluded;
- systems and components active;
- source of truth by entity and field;
- allowed writers and action authority;
- identity and access model;
- data movement, retention, and reconciliation;
- service and business owners;
- SLOs, recovery, and support;
- temporary components and debt;
- fixed and variable costs;
- entry criteria;
- exit criteria;
- rollback, forward-recovery, or containment path;
- benefits expected and how measured;
- assumptions and review triggers.

## Authority during coexistence

Coexistence fails when two systems can change the same truth without a clear rule.

Create an authority matrix for every transition.

| Entity or action | Current authority | Transition authority | Target authority | Conflict/reconciliation |
|---|---|---|---|---|
| Project identity | ERP/project setup | Canonical mapping service validates both | Governed project domain | Quarantine unknown mappings |
| Posted actual cost | ERP | ERP | ERP or approved successor | Reconcile amounts and IDs |
| Risk recommendation | None/manual | Read-only intelligence service | Intelligence service | Versioned evidence and override |
| Project task creation | Project platform/user | Human only | Policy-approved service plus human | Stable operation ID and status lookup |
| User entitlement | Identity provider | Identity provider | Identity provider | Source removal wins |
| Schedule version | Scheduler | Scheduler with replicated snapshot | Scheduler/approved successor | Source version and data date |

Prefer one writer per field or state transition. If dual write is unavoidable, define ordering, idempotency, conflict resolution, and repair.

## Dependency types

A roadmap should include more than technical prerequisites.

### Capability dependencies

A later user outcome requires an earlier business or platform capability.

Example: AI project-risk explanations require governed project identity and source lineage before model selection matters.

### Data dependencies

Identity, quality, history, semantics, access, or retention must be resolved.

### Technical dependencies

APIs, networks, environments, platforms, capacity, or migration tooling.

### Organizational dependencies

An owner, team, skill, support model, or decision right must exist.

### Commercial dependencies

Procurement, contract, licensing, vendor support, termination, or capacity reservation.

### Regulatory and policy dependencies

Privacy review, record retention, segregation of duties, clinical/safety review, or audit evidence.

### Operational dependencies

Runbooks, SLOs, observability, support, recovery, and incident response.

### User and process dependencies

Training, process standardization, adoption, change management, and removal of shadow work.

## Dependency graph

```mermaid
flowchart TD
    I["Canonical identity"] --> D["Governed source data"]
    D --> R["Read-only pilot"]
    P["Platform and ownership"] --> R
    R --> C["Cohort production"]
    C --> A["Controlled actions"]
    E["Evaluation and policy"] --> R
    E --> A
```

The graph exposes critical paths, parallel work, and false prerequisites. Do not automatically put all platform work before user learning; create the minimum safe platform needed for each stage.

## Sequencing principles

### Sequence by uncertainty

Test the assumptions most likely to invalidate the program before expensive commitments.

### Sequence by irreversibility

Delay high-exit-cost choices until evidence is sufficient. Establish boundaries and export before data and user dependence grow.

### Sequence authority last

Read, observe, recommend, approve, act. Each increase in authority requires new evidence.

### Sequence consumers before retirement

Migrate and verify consumers, records, identities, and support before shutting down the provider or legacy system.

### Sequence semantic work early

Canonical identity, source ownership, and metric meaning often constrain the program more than infrastructure.

### Sequence for independent value

Each state should deliver a usable capability or reduce material risk. A long sequence of invisible foundations invites loss of sponsorship.

### Sequence around business calendars

Month-end, payroll, project closeout, benefit enrollment, seasonal demand, and regulatory reporting affect safe cutovers and evidence windows.

### Sequence ownership with technology

Do not deliver a platform or service before its operating owner and decision rights exist.

## Waves and cohorts

Migrate in sticky cohorts where each record or user has one authoritative path.

Possible cohort keys:

- project;
- business unit;
- customer/tenant;
- geography;
- vendor;
- workflow type;
- record creation date;
- patient population or clinic;
- low-risk versus high-risk action.

Choose cohorts that limit cross-boundary transactions. Random percentages can be unsuitable when a project or patient workflow spans both systems.

## Architecture runway

Architecture runway is the near-term enabling capability required for upcoming valuable changes.

Good runway:

- solves a known dependency;
- is tied to a near-term outcome;
- has a consuming team;
- is small enough to validate;
- includes ownership and operation;
- avoids speculative generalization.

Examples:

- canonical project IDs before cross-system project analytics;
- workload identity before production connectors;
- stable operation identity before ERP writes;
- an evaluation harness before model/provider expansion;
- restore and reconciliation before authoritative migration.

Runway is not permission to build a large platform in anticipation of unknown use.

## Temporary architecture and transition debt

Transition components need explicit lifecycle:

- purpose;
- owner;
- consumers;
- cost;
- risk;
- expiry or removal trigger;
- monitoring;
- replacement/retirement plan.

Examples include:

- dual-write path;
- reconciliation job;
- legacy adapter;
- compatibility schema;
- temporary export;
- feature flag;
- manual approval;
- elevated support coverage;
- shadow index.

Track transition debt separately from enduring architecture. Otherwise temporary bridges become permanent critical systems.

## Benefits map

Link delivery outputs to behavior and business outcomes.

```text
Capability delivered
  -> user/process change
  -> operational leading indicator
  -> business outcome
  -> strategic benefit
```

Example:

```text
Governed project-risk view
  -> project manager reviews cited exceptions weekly
  -> earlier acknowledged schedule/cost issues
  -> reduced unresolved exposure and reconciliation effort
  -> more predictable project performance
```

A deployed dashboard is an output, not a benefit.

## Benefit measures

### Baseline

Measure current behavior before change:

- cycle time;
- manual hours;
- exception volume and age;
- duplicate or correction rate;
- decision delay;
- source freshness;
- support effort;
- incident exposure;
- cost per workflow;
- user confidence and adoption.

### Leading indicators

Show whether the new capability is being used as intended:

- eligible cohort coverage;
- weekly active target users;
- source freshness and mapping coverage;
- recommendations reviewed;
- overrides and reasons;
- time to acknowledge exceptions;
- manual reconciliation steps removed;
- support and training demand.

### Lagging outcomes

Show realized business impact:

- reduced processing or resolution time;
- reduced duplicate/correction cost;
- improved forecast or schedule decision timeliness;
- avoided incidents;
- improved collection or throughput;
- reduced operating cost;
- improved patient/referral continuity where applicable.

### Guardrails

Prevent apparent benefit from shifting harm elsewhere:

- access violations;
- missed material issues;
- false escalation burden;
- user workaround growth;
- cost amplification;
- reliability degradation;
- safety or compliance events;
- employee/customer/patient burden.

## Attribution and causality

Benefits rarely come from technology alone. Process, training, incentives, seasonality, portfolio mix, and staffing change simultaneously.

Use:

- baseline and trend;
- staged cohort comparison;
- phased rollout;
- matched historical or operational comparison;
- qualitative workflow evidence;
- explicit confounders;
- ranges rather than false precision.

The goal is decision-quality evidence, not perfect experimental causality.

## Benefit ownership

Each benefit needs:

- business owner;
- baseline;
- target and range;
- eligible population;
- measure source;
- review cadence;
- expected realization window;
- dependencies;
- guardrails;
- action if benefit does not appear.

Engineering owns capability delivery and technical evidence. Business owners own process adoption and benefit realization. Neither can succeed alone.

## Roadmap decision gates

A gate is a decision, not a ceremony.

### Advance

Evidence supports the next increase in scope, spend, data, users, or authority.

### Hold

The state remains valuable, but uncertainty or readiness prevents expansion.

### Pivot

The outcome remains desirable, but architecture, workflow, vendor, or sequence changes.

### Stop

Expected value no longer justifies cost or risk.

### Roll back or contain

A recent transition causes unacceptable impact; use the declared recovery path.

Every gate should use predeclared evidence and decision authority.

## Roadmap artifacts

Maintain a small connected set:

- capability map;
- current and target architecture;
- transition-state specifications;
- dependency graph;
- authority matrix;
- decision/ADR ledger;
- risk and exception register;
- benefit map and measurement plan;
- release/cohort plan;
- retirement checklist;
- roadmap assumptions and triggers.

Do not create competing roadmaps for technology, data, security, and product that cannot be reconciled.

## Rolling-wave planning

Plan near-term transitions in detail and future states at lower resolution.

Review when:

- evidence changes assumptions;
- vendor or regulation changes;
- cost or capacity changes;
- an incident reveals a dependency;
- adoption differs from forecast;
- a benefit fails to appear;
- a decision option approaches expiry;
- team ownership changes.

A roadmap that never changes is probably not incorporating learning.

## Program increments versus architecture states

A project milestone may complete work without changing the operating state. “Connector developed” does not mean data is authorized, reconciled, supported, or used.

Define completion through state evidence:

- target cohort active;
- authority changed;
- old path disabled for cohort;
- data reconciled;
- support transferred;
- benefit leading indicator observable;
- temporary component retirement scheduled.

## FDE roadmap pattern

An FDE engagement often follows:

1. workflow discovery and baseline;
2. source/identity/constraint mapping;
3. thin end-to-end prototype;
4. authorized shadow evaluation;
5. bounded read-only pilot;
6. cohort production with internal owner;
7. productization of reusable capabilities;
8. controlled action authority, if justified;
9. operational handoff and FDE exit;
10. scale, pivot, or stop.

The FDE should make customer-specific and reusable product work explicit. Otherwise bespoke transition code silently becomes the permanent product.

## AI roadmap considerations

Every state must specify:

- model/provider and version policy;
- prompt, retrieval, tool, and policy versions;
- evaluation evidence;
- data and feedback use;
- human review and override;
- action permissions;
- cost and latency;
- fallback and kill switch;
- monitoring and incident process.

Model improvement is not the only path to benefit. Better source data, workflow, retrieval, policy, or user interface may deliver more value.

Do not place “autonomous agent” as an inevitable final state. The right target may retain human authority.

## Failure modes

### Date-only roadmap

**Failure:** quarters contain projects but no operating state or evidence.

**Control:** specify capabilities, authority, coexistence, entry/exit, and benefit per state.

### Big-bang target

**Failure:** current architecture jumps directly to target without operable transitions.

**Control:** design safe intermediate states and cohort paths.

### Infrastructure-first program

**Failure:** a large platform is built before a user capability validates demand.

**Control:** pair minimum runway with thin end-to-end outcomes.

### Ignoring authority

**Failure:** old and new systems both write the same truth.

**Control:** field/state authority matrix and reconciliation.

### Hidden transition debt

**Failure:** adapters, flags, dual paths, and manual controls never disappear.

**Control:** owner, expiry, cost, monitoring, and retirement gate.

### Technical critical path only

**Failure:** procurement, policy, ownership, training, and support delay launch.

**Control:** model all dependency types.

### Random rollout percentage

**Failure:** one business workflow spans old and new paths and becomes inconsistent.

**Control:** migrate sticky cohorts with one authoritative route.

### Output equals benefit

**Failure:** deployment is celebrated while user behavior and outcome do not change.

**Control:** benefit map, baseline, leading indicators, lagging outcomes, and guardrails.

### Vanity adoption

**Failure:** logins rise while manual work, errors, or decision time remain unchanged.

**Control:** measure workflow behavior and business consequence.

### Benefits without owner

**Failure:** engineering delivers but nobody changes process or incentives.

**Control:** named business owner and realization actions.

### Permanent pilot

**Failure:** useful capability remains on temporary credentials, funding, and support.

**Control:** production gate, internal ownership, or explicit stop.

### Scale before semantics

**Failure:** inconsistent project IDs and metric definitions spread across the platform.

**Control:** establish identity and meaning before broad replication.

### Retirement assumed

**Failure:** new system launches while old licenses, jobs, data, and support remain.

**Control:** explicit retirement state and closure evidence.

### Fixed roadmap under new evidence

**Failure:** teams preserve dates after assumptions fail.

**Control:** rolling-wave replanning and decision gates.

### AI authority as maturity ladder

**Failure:** autonomy expands because it is seen as progress, not because evidence supports it.

**Control:** separate authority decisions and retain human control where appropriate.

## Tradeoffs

- **Near-term value versus architecture runway:** thin outcomes build evidence; insufficient foundations create repeated rework.
- **Detailed plan versus adaptability:** detail enables coordination; distant precision creates false certainty.
- **Parallel work versus dependency risk:** concurrency shortens schedule; premature work may be invalidated.
- **Coexistence versus simplicity:** gradual migration lowers cutover risk; dual operation raises cost and complexity.
- **Cohort safety versus speed:** bounded rollout contains failure; broad rollout generates evidence faster.
- **Standardization versus local migration fit:** common patterns reduce support cost; domains have different calendars and semantics.
- **Leading indicators versus business outcomes:** early measures guide action; they may not translate into final value.
- **Benefit ambition versus attribution:** broad strategic benefits motivate investment; they are harder to attribute.
- **Target-state clarity versus option preservation:** a target aligns work; excessive detail locks in premature choices.
- **Retirement speed versus recovery:** early shutdown realizes savings; staged closure exposes hidden consumers.
- **Central program control versus domain ownership:** central sequencing manages dependencies; domains own meaning and adoption.
- **Automation versus human control:** more automation may improve speed; manual authority may remain the safer target.

## Construction example: roadmapping a project-intelligence platform

A contractor wants to combine project-management financials, ERP actuals, schedules, payroll, estimating history, documents, and AI risk explanations.

### State 0: current workflow

- project managers reconcile dashboards, exports, and spreadsheets;
- ERP owns posted actuals and payment state;
- project platform owns declared project-management records;
- scheduler owns versioned schedules;
- project/cost identities are inconsistent;
- risk review is manual and difficult to measure.

Baseline manual effort, exception age, source freshness, mapping gaps, support load, and decision delay are measured.

### State 1: governed foundation and thin read model

- canonical project, vendor, commitment, and cost-code mappings exist;
- source ownership and semantic contracts are declared;
- read-only connectors use workload identities;
- freshness, completeness, lineage, and reconciliation are visible;
- no AI is required for the first value.

Benefit: fewer manual joins and clearer source trust.

Exit criteria include representative mapping coverage, project-scoped access, reconciliation, ownership, and user validation.

### State 2: shadow risk analysis

- deterministic rules and AI explanations run without user-visible decisions;
- historical and current cases are evaluated;
- stale/incomplete inputs trigger abstention;
- model/provider cost and latency are measured;
- source systems remain authoritative.

Benefit: evidence about incremental AI value without workflow dependence.

### State 3: bounded read-only pilot

- selected projects receive cited risk views;
- project managers review, override, and provide reasons;
- deterministic source views remain available;
- support and kill switch exist;
- manual process remains fallback.

Benefit: earlier acknowledged risks and reduced review effort for the cohort.

### State 4: cohort production

- durable product/service owner;
- SLOs, runbooks, recovery, cost budgets, evaluation gates;
- sticky project cohorts use the new review workflow;
- old reports are removed only for those cohorts after evidence.

Benefit: sustained workflow change and measurable operating economics.

### State 5: controlled task creation

- approved risks can create project tasks;
- human approval, scoped policy, stable operation IDs, reconciliation, limits, audit, and compensation exist;
- timeout after possible success is tested;
- ERP financial writes remain prohibited.

Benefit: reduced action delay without changing financial authority.

### State 6: scale or stop at the right boundary

The organization may expand cohorts, add approved actions, replace a source, or retain human review permanently. “Full autonomy” is not assumed.

### Dependencies

Critical path:

1. identity and source semantics;
2. project access and connector authorization;
3. data reconciliation;
4. user workflow/evaluation;
5. internal ownership and support;
6. action-safety controls.

Commercial, training, and project-calendar dependencies are planned alongside technical work.

## Healthcare operations variation

A health system roadmaps a referral-intelligence capability.

Current state includes EHR workflows, external fax/document sources, manual queues, and local spreadsheets. Transition states begin with patient matching and governed source visibility, then retrospective evaluation, silent shadowing, coordinator recommendations, bounded production, and only if justified, limited automated routing.

The EHR remains authoritative for patient and clinical facts. Each state specifies minimum-necessary access, audit, clinical oversight, downtime operation, retention, correction, and patient-safety guardrails.

Benefit measures include referral completeness, time to coordinator review, unresolved referral age, duplicate handling, and continuity—balanced by false-priority burden and safety events.

## Interview prompt

> A contractor has an ERP, project-management platform, scheduling tool, payroll system, estimating data, documents, dashboards, and spreadsheets. Leadership wants an AI project-intelligence platform and asks for a twelve-month roadmap. Design current, transition, and target states; map dependencies and authority; sequence cohorts; manage temporary architecture; measure benefits; and explain what would make you advance, hold, pivot, or stop.

## Worked answer

### 1. Start with capability and baseline

I would define the outcome as earlier, evidence-backed identification and resolution of project schedule-cost risk. I would baseline manual effort, source freshness, mapping coverage, exception age, decision delay, support load, current costs, and access gaps.

### 2. Map current authority and dependencies

ERP owns posted actuals/payment; project platform owns governed project records; scheduler owns schedule versions; identity provider owns users. I would discover APIs, exports, jobs, spreadsheets, manual steps, contracts, support, and business calendars.

### 3. Define state-based roadmap

I would use:

1. governed identity/semantic foundation plus thin read model;
2. shadow deterministic/AI analysis;
3. bounded read-only pilot;
4. cohort production with durable ownership;
5. approved task creation;
6. broader scale or deliberate stop at a human-reviewed boundary.

Each state is independently operable and valuable.

### 4. Specify every state

For each, I would document users, capability, components, field/action authority, data movement, access, owner, SLO, recovery, temporary debt, cost, entry/exit evidence, benefit, and recovery path.

### 5. Sequence by uncertainty and irreversibility

I would resolve project identity, semantics, access, and data coverage before major platform or model commitments. I would test AI value before long contracts. I would add action authority only after read-only value and operation are proven.

### 6. Use sticky cohorts

Projects move as cohorts so one risk-review path is authoritative. I would avoid random record percentages where project workflows cross paths.

### 7. Govern coexistence

Adapters, shadow paths, reconciliation jobs, flags, and manual fallbacks receive owners and removal triggers. Authority matrices prevent dual writes. Historical, open, and new records have explicit treatment.

### 8. Tie outputs to benefits

A governed risk view should lead to regular review, earlier acknowledgment, reduced reconciliation, and better project decisions. I would track eligible coverage, active use, review/override behavior, exception age, manual work, support, unit cost, and guardrails.

### 9. Define gates

Advance if hard controls, outcome evidence, operating readiness, and economics pass. Hold when the current state provides value but readiness is incomplete. Pivot if workflow/vendor/model assumptions fail. Stop if benefits do not justify lifecycle cost or sustainable ownership is absent.

### 10. Replan continuously

I would review when evidence, incidents, vendor terms, project calendars, costs, adoption, or option expiry change. The twelve-month horizon communicates direction, not false certainty.

**One-line conclusion:** roadmap the enterprise through safe, valuable operating states—sequence by dependency, uncertainty, and authority, then fund the next transition only when evidence shows both readiness and realized benefit.

## References

- [The Open Group — TOGAF Standard](https://www.opengroup.org/togaf)
- [AWS Prescriptive Guidance — Migration process](https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-process/)
- [Google Cloud Architecture Framework — System design](https://cloud.google.com/architecture/framework/system-design)
- [Martin Fowler — Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html)
- [FinOps Framework](https://www.finops.org/framework/)
- [Google Site Reliability Engineering — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Software Engineering Institute — Architecture Tradeoff Analysis Method](https://www.sei.cmu.edu/our-work/software-architecture/architecture-tradeoff-analysis-method-atam/)
