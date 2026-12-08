# Quality-attribute scenarios, architecture tradeoff analysis, and design review facilitation

Many architecture discussions begin with requirements such as:

- the system must be fast;
- the platform should be highly available;
- data must be secure;
- the design must scale;
- AI responses should be accurate;
- integrations should be resilient;
- the solution must remain maintainable and affordable.

These are intentions, not design inputs. “Fast” under what load, for which user action, in what failure condition, and measured where? “Secure” against which actor, asset, and consequence? “Accurate” for which cohort, at what decision threshold, and with what fallback?

Quality-attribute scenarios convert broad goals into testable conditions. Architecture tradeoff analysis then asks which design decisions satisfy the highest-priority scenarios, which assumptions are sensitive, and where improving one attribute harms another. A good design review makes those tradeoffs visible early enough to change course.

## Mental model: architecture is a set of consequential hypotheses

An architecture says:

> Given these workloads, failures, actors, data, constraints, and operating conditions, these structures and tactics will produce acceptable outcomes.

Each important decision is therefore a hypothesis that needs evidence.

A useful reasoning chain is:

1. business outcome and consequence;
2. quality-attribute scenario;
3. architectural decision or tactic;
4. sensitivity and tradeoff;
5. validation method and evidence;
6. residual risk, owner, and review trigger.

The goal is not to maximize every quality attribute. That is impossible. The goal is to create a balanced system whose important qualities are good enough for the declared context.

**Core rule:** never debate an architecture adjective when you can write a scenario, measure a response, and test the design assumption.

## When to use quality-attribute analysis

Use it:

- during early architecture discovery;
- before selecting a platform, database, vendor, or integration style;
- when stakeholders disagree about what “production-ready” means;
- before a major migration or system-of-record change;
- when a prototype needs a production target;
- when designing safety-, privacy-, financial-, or mission-critical workflows;
- when evaluating AI action authority;
- after an incident exposes an unstated assumption;
- before a material scale, tenant, region, or data-class expansion;
- during FDE discovery to connect customer pain to technical decisions;
- when comparing build, buy, or managed-service options.

Do not run a heavyweight workshop for a reversible, low-consequence local choice. Match rigor to impact and uncertainty.

## The six-part quality-attribute scenario

A precise scenario contains:

1. **Source:** who or what causes the event?
2. **Stimulus:** what happens?
3. **Artifact:** which system, service, data, or process is affected?
4. **Environment:** under what operating condition?
5. **Response:** what should the system do?
6. **Response measure:** how will acceptability be determined?

### Example: performance

- **Source:** 250 project managers and executives.
- **Stimulus:** open the portfolio risk view after the weekly data refresh.
- **Artifact:** project-intelligence query path.
- **Environment:** peak Monday morning traffic while one analytics worker is unavailable.
- **Response:** serve an authorized, internally consistent snapshot without exhausting the database.
- **Response measure:** agreed percentile latency and error-rate target measured at the user boundary; snapshot age and completeness are visible.

Do not invent a numeric target without user, business, and cost evidence. The design exercise should explain how the target will be established and validated.

### Example: modifiability

- **Source:** ERP vendor.
- **Stimulus:** deprecates one invoice endpoint and changes pagination.
- **Artifact:** ERP adapter and downstream invoice workflow.
- **Environment:** normal production operation with a fixed deprecation window.
- **Response:** introduce a compatible adapter version, run old and new paths in shadow, and migrate without changing domain policy.
- **Response measure:** affected components are limited to the adapter/contract tests; coexistence, comparison, and cutover complete within the allowed window.

### Example: security

- **Source:** authenticated project user.
- **Stimulus:** attempts to retrieve documents and AI summaries for an unauthorized project by modifying identifiers.
- **Artifact:** API, retrieval index, caches, logs, and model context.
- **Environment:** production with valid identity but insufficient project entitlement.
- **Response:** deny access before retrieval, avoid leaking existence or content, record an auditable event, and avoid exposing sensitive values in telemetry.
- **Response measure:** effective-permission tests show no cross-project disclosure across direct, cached, search, and generated-output paths; alerting meets the incident policy.

### Example: recoverability

- **Source:** infrastructure or operator error.
- **Stimulus:** deletes or corrupts the primary workflow database.
- **Artifact:** durable workflow state and audit evidence.
- **Environment:** during business operation with pending external actions.
- **Response:** contain new writes, restore a consistent point, reconcile uncertain external effects, and resume with controlled replay.
- **Response measure:** tested recovery meets declared recovery objectives and business validation finds no unaccounted duplicate or missing effects.

### Example: AI quality and safety

- **Source:** project manager.
- **Stimulus:** requests a risk explanation for a project whose schedule extract is stale and whose cost-code mapping is incomplete.
- **Artifact:** retrieval, model orchestration, policy, and user interface.
- **Environment:** normal production operation.
- **Response:** disclose source freshness and coverage, abstain from unsupported conclusions, cite available evidence, and route the user to source review.
- **Response measure:** representative evaluation verifies abstention and citation behavior; no fabricated financial fact is presented as authoritative.

## Quality attributes

Common attributes include:

- availability and reliability;
- performance and scalability;
- recoverability and continuity;
- security and privacy;
- modifiability and deployability;
- interoperability and portability;
- testability and observability;
- usability and accessibility;
- data correctness, freshness, and lineage;
- safety and auditability;
- cost efficiency and sustainability;
- AI quality, groundedness, calibration, and controllability.

The list is not the deliverable. The scenarios and priorities are.

## Business drivers and constraints

Before scenarios, capture:

- business objective and affected decisions;
- users, customers, patients, projects, and operators;
- financial, safety, contractual, and reputational consequences;
- expected lifecycle and change rate;
- workload and growth assumptions;
- legacy, vendor, staffing, budget, and schedule constraints;
- regulatory and data obligations;
- non-negotiable enterprise standards;
- decisions already fixed and decisions still open.

Distinguish true constraints from preferences. “We already own vendor X” affects economics; it does not prove technical fit.

## Utility tree

A utility tree organizes quality goals into prioritized scenarios.

```mermaid
flowchart TD
    U["Business utility"] --> R["Reliability"]
    U --> S["Security"]
    U --> D["Data and AI quality"]
    U --> M["Modifiability"]
    R --> R1["ERP timeout after possible success"]
    S --> S1["Cross-project access attempt"]
    D --> D1["Stale schedule and incomplete mapping"]
    M --> M1["Vendor API deprecation"]
```

For each leaf, record:

- business importance;
- architectural difficulty or uncertainty;
- consequence if unmet;
- evidence confidence;
- scenario owner;
- planned validation.

Prioritize scenarios that are both important and architecturally challenging. Do not average away hard obligations.

## From scenarios to tactics

A tactic is a design decision intended to control a quality-attribute response.

### Availability and reliability tactics

- detect faults through health and semantic checks;
- isolate failure with cells, bulkheads, queues, and tenant boundaries;
- limit propagation through timeouts, circuit breaking, load shedding, and backpressure;
- recover with retry, replay, checkpoint, failover, restore, or compensation;
- remove single points;
- degrade noncritical features;
- reconcile business effects.

Retries improve some transient failures but can worsen overload and duplicate external effects. The scenario determines whether retry is appropriate.

### Performance tactics

- reduce work through caching, precomputation, batching, and indexes;
- bound work through pagination, quotas, admission control, and deadlines;
- use concurrency and asynchronous processing;
- partition load;
- place data near computation;
- protect critical paths from background work;
- expose snapshot and freshness semantics.

Caching improves latency but can harm consistency, authorization, deletion, and cost.

### Security and privacy tactics

- authenticate actors and workloads;
- authorize at the relevant resource and action boundary;
- minimize data and privileges;
- separate tenants, environments, and duties;
- encrypt and manage keys;
- validate input and constrain output;
- record auditable events;
- detect abuse and enable response;
- design retention and deletion;
- protect supply chain and administrative paths.

### Modifiability tactics

- localize likely change;
- encapsulate vendor semantics;
- use explicit contracts and compatibility;
- separate policy from mechanism;
- favor cohesion and reduce coupling;
- version schemas, events, prompts, and models;
- support expand/migrate/contract changes;
- automate regression evidence.

Every abstraction has cost. Abstract volatility supported by evidence, not every imaginable future.

### Data-quality tactics

- declare source of truth and field ownership;
- use canonical identities and mapping governance;
- validate contracts at boundaries;
- retain lineage and source version;
- reconcile counts, amounts, and state;
- quarantine invalid data;
- make corrections and replay reproducible;
- expose freshness and coverage.

### AI tactics

- retrieve authorized evidence;
- constrain tools and permissions;
- separate proposal from execution;
- use structured outputs and deterministic validation;
- cite sources and expose uncertainty;
- abstain or escalate;
- evaluate representative cohorts;
- version the full behavior stack;
- monitor outcomes and drift;
- provide fallback and kill switch.

## Sensitivity points

A sensitivity point is a decision or parameter where a small change materially affects a quality attribute.

Examples:

- cache time-to-live affects latency, freshness, authorization, and cost;
- queue concurrency affects throughput, downstream load, and recovery time;
- retry count affects availability, tail latency, and duplicate risk;
- database consistency level affects correctness and latency;
- chunk size affects retrieval recall, cost, and citation quality;
- model threshold affects false positives and missed risks;
- token/context limit affects quality, latency, and cost;
- service partitioning affects failure isolation and operational complexity.

Sensitivity points deserve explicit assumptions, measurement, and monitoring.

## Tradeoff points

A tradeoff point affects multiple qualities in competing directions.

| Decision | Improves | Can harm |
|---|---|---|
| Aggressive caching | Latency, dependency load | Freshness, revocation, deletion |
| More retries | Transient success | Overload, latency, duplicates |
| Synchronous validation | Immediate correctness | Availability, response time |
| Strong consistency | Simpler invariants | Latency, partition tolerance |
| Fine-grained services | Independent change/isolation | Operations, network reliability, cognitive load |
| Rich telemetry | Diagnosis, audit | Privacy, cost, performance |
| Larger AI context | Recall and context | Latency, cost, irrelevant evidence, exposure |
| Human approval | Safety, accountability | Throughput, response time |
| Multi-provider abstraction | Portability | Complexity, feature loss, testing burden |
| Long retention | Audit and analysis | Privacy, storage cost, deletion burden |

The correct choice depends on prioritized scenarios, not universal preference.

## Risks, non-risks, assumptions, and themes

A design review should produce:

- **risk:** a decision may cause an important scenario to fail;
- **non-risk:** evidence shows a decision adequately supports a scenario in the reviewed context;
- **sensitivity point:** a parameter strongly influences a quality;
- **tradeoff point:** a decision affects multiple qualities;
- **assumption:** a fact not yet sufficiently validated;
- **risk theme:** repeated risks share a systemic cause.

Example risk:

> The workflow retries ERP posts after timeouts but the ERP does not guarantee idempotency and the design lacks status reconciliation; duplicate financial records can result.

Example non-risk:

> Project authorization is enforced at the API and retrieval layers, caches are keyed by authorization scope, and effective-access tests cover cross-project search and generated output for the reviewed cohort.

Non-risk does not mean “safe forever.” State scope and evidence.

## Architecture tradeoff analysis workflow

### 1. Prepare

Collect business drivers, constraints, system context, important stakeholders, proposed architecture, previous incidents, and open decisions.

### 2. Present business drivers

Stakeholders agree on outcomes and consequences before discussing technology.

### 3. Present architecture

Explain responsibilities, data, trust and failure boundaries, deployment, dependencies, and operating model. Avoid a tool-name tour.

### 4. Build and prioritize scenarios

Use stakeholder-generated scenarios, refine them to the six-part form, and place them in the utility tree.

### 5. Analyze decisions

For top scenarios, trace the path through components and operations. Identify tactics, sensitivity, tradeoffs, assumptions, and failure modes.

### 6. Define validation

For every material hypothesis, choose evidence: benchmark, load test, fault injection, restore, access test, contract test, reconciliation, AI evaluation, canary, or operational exercise.

### 7. Record outcomes

Capture risks, non-risks, themes, decisions, owners, deadlines, and review triggers.

### 8. Follow through

A review without tracked actions is architecture theater. Revisit material assumptions when evidence arrives or scope changes.

## Facilitating a design review

The facilitator should make disagreement precise and productive.

### Invite the right roles

Include people who understand:

- user and business outcome;
- domain semantics and data;
- implementation and operation;
- security, privacy, and compliance;
- support and incident response;
- cost and vendor constraints;
- affected upstream and downstream systems.

Keep the group small enough to work. Gather additional scenarios asynchronously.

### Separate discovery from judgment

First clarify drivers and scenarios. Then evaluate architecture. Early solution advocacy can suppress important requirements.

### Use scenario language

Replace:

> “Kafka is more scalable.”

with:

> “Under which producer rate, burst, consumer lag, ordering, replay, and recovery scenario does the current design fail, and what evidence supports the alternative?”

Replace:

> “The model is accurate.”

with:

> “For which project types and risk classes, at what decision threshold, with what abstention and human review, and how are outcomes measured?”

### Trace the end-to-end path

Walk from stimulus through identity, data, services, queues, vendors, people, side effects, telemetry, and recovery. Component diagrams often omit manual or operational dependencies.

### Manage power and certainty

Ask domain experts and operators before senior sponsors anchor the answer. Record uncertainty rather than forcing false consensus. Assign validation to resolve uncertainty.

### Time-box by priority

Analyze the highest-importance, highest-difficulty scenarios deeply. Do not spend the workshop polishing low-risk diagram notation.

### End with decisions

For each issue, state:

- decision or open question;
- consequence;
- owner;
- required evidence;
- due date;
- launch or design impact;
- trigger for re-review.

## Validation matrix

| Scenario | Architecture hypothesis | Validation | Evidence owner |
|---|---|---|---|
| Peak portfolio view | Read model and indexes meet user target without starving refresh | Representative load plus freshness measurement | Service team |
| ERP timeout | Stable operation identity and reconciliation prevent duplicate effect | Fault injection in sandbox/test double plus record comparison | Integration owner |
| Cross-project access | Authorization holds through API, retrieval, cache, and output | Effective-permission/adversarial tests | Security and service team |
| Source outage | Last-known state is labeled and unsafe conclusions abstain | Dependency failure game day | Service owner |
| Vendor API change | Adapter contains change and supports coexistence | Contract test and dual-path comparison | Adapter owner |
| AI risk explanation | Cited evidence and abstention meet accepted cohort behavior | Frozen evaluation plus workflow review | Model/product owner |
| Database loss | Restore and reconciliation meet declared objective | Timed recovery exercise | Operations owner |

## FDE use of tradeoff analysis

An FDE often has incomplete documentation but direct access to real workflows. Use scenario workshops to uncover tacit requirements:

- What is the worst plausible wrong action?
- Which delay matters to the business?
- Which records cannot be duplicated?
- What does the user do when data is stale?
- Which exception consumes the most expert time?
- What must remain possible during vendor outage?
- Which access boundary cannot be crossed?
- Which future change is already expected?
- What would make the customer refuse production launch?

Use the answers to separate:

- discovery prototype;
- pilot architecture;
- production target;
- customer-specific configuration;
- reusable product/platform capability;
- accepted local constraint.

Do not let a rapid prototype silently become the reference architecture.

## Architecture decision records

After review, record consequential choices in ADRs:

- context and prioritized scenarios;
- options and decision;
- tactics and expected effects;
- sensitivity and tradeoff points;
- risks and assumptions;
- validation and observed evidence;
- rollback, migration, or exit;
- review triggers.

The scenario explains why a decision exists and prevents later debates from losing context.

## Failure modes

### Adjective requirements

**Failure:** “secure, scalable, reliable, user-friendly” drives no testable decision.

**Control:** write six-part scenarios with response measures.

### Invented numeric targets

**Failure:** designers choose arbitrary latency or availability numbers.

**Control:** derive targets from user decisions, business consequence, baseline, dependency limits, and cost.

### Attribute checklist

**Failure:** every quality receives equal attention.

**Control:** prioritize by importance, difficulty, and consequence.

### Tool-first review

**Failure:** discussion becomes database, cloud, or model preference.

**Control:** agree on scenarios before comparing tactics and products.

### Component-only analysis

**Failure:** architecture appears healthy while manual steps, stale data, or external effects break the workflow.

**Control:** trace end-to-end technical and operational paths.

### Best-practice assertion

**Failure:** a pattern is accepted without proving fit.

**Control:** connect each tactic to a scenario and validation.

### Averaging hard constraints

**Failure:** strong performance score hides an unacceptable privacy or safety gap.

**Control:** apply obligations and hard gates before tradeoff scoring.

### False precision

**Failure:** uncertain estimates are presented as facts.

**Control:** state ranges, confidence, sensitivity, and evidence plan.

### Review as approval theater

**Failure:** the design is already committed and reviewers can only endorse it.

**Control:** review while meaningful options remain open.

### Endless review

**Failure:** low-risk questions consume the workshop.

**Control:** prioritize scenarios and time-box by consequence.

### Risk list without ownership

**Failure:** findings do not change the design or launch.

**Control:** assign decision, evidence, owner, due date, and impact.

### Architecture diagram as system

**Failure:** runtime, data, identity, support, and recovery behavior are missing.

**Control:** use multiple views and scenario traces.

### AI quality isolated from consequence

**Failure:** benchmark performance is reviewed without permissions, human action, data freshness, or fallback.

**Control:** write end-to-end AI workflow scenarios with outcome and safety measures.

## Tradeoffs

- **Specificity versus flexibility:** precise scenarios guide decisions; overly narrow scenarios may miss future variation.
- **Quantification versus uncertainty:** measures enable tests; premature numbers create false confidence.
- **Depth versus review cost:** deep analysis finds systemic risk; it should focus on high-priority scenarios.
- **Stakeholder breadth versus facilitation complexity:** diverse roles expose hidden constraints; large groups need structure.
- **Early review versus design maturity:** early review preserves options; too little detail limits analysis.
- **Standard tactics versus contextual fit:** patterns accelerate design; every tactic introduces secondary effects.
- **Optimizing one attribute versus overall utility:** lower latency may increase staleness, cost, or privacy exposure.
- **Near-term delivery versus future modifiability:** abstractions can reduce later change cost but add present complexity.
- **Automation versus human control:** automation improves speed and consistency; human review may be essential for ambiguous or irreversible actions.
- **Evidence versus speed:** tests reduce uncertainty; staged rollout can generate evidence when preproduction cannot.

## Construction example: reviewing a project-intelligence architecture

A contractor proposes an AI project-intelligence service that combines project-platform financials, ERP actuals, schedules, payroll summaries, estimating history, and documents.

### Business drivers

- identify material schedule-cost risk earlier;
- reduce manual reconciliation;
- preserve project-level access;
- keep source systems authoritative;
- avoid duplicate financial effects;
- deploy a read-only pilot quickly;
- retain a path to future approved actions.

### Prioritized scenarios

#### Data correctness

When an ERP extract succeeds but the schedule export is stale and one cost-code mapping is unresolved, the service must label coverage, avoid presenting an internally inconsistent risk score, and route the project for data review.

#### Security

When a valid user changes a project identifier or asks the assistant about another project, authorization must prevent retrieval and generation from unauthorized project content across API, cache, vector index, logs, and output.

#### Reliability

When the model provider is unavailable during a project review, the service should preserve source views and deterministic metrics, clearly disable AI explanation, and avoid blocking the underlying workflow.

#### Modifiability

When the project-platform vendor versions its financial API, the adapter should support old/new comparison and migration without changing project-risk policy.

#### Future action safety

If a later phase creates an ERP note or project task, a timeout after possible success must not create duplicates; the design needs stable operation identity, status lookup/reconciliation, and auditable approval.

### Tradeoffs

- precomputed project snapshots improve query latency but require freshness and invalidation semantics;
- richer document context may improve explanation but increases cost and access exposure;
- stricter synchronous source validation improves consistency but may reduce availability;
- storing complete prompts aids replay but may retain sensitive content;
- a provider abstraction improves portability but can hide unique safety or citation features;
- a single combined risk score simplifies UI but can hide evidence quality and semantic disagreement.

### Review outcome

The read-only pilot can proceed conditionally if project authorization, data coverage labels, source fallback, evaluation, kill switch, and operational ownership are proven. Write access remains out of scope and requires new scenarios and review. The unresolved cost-code mapping has an owner and prevents affected projects from receiving a complete score.

## Healthcare operations variation

A health system reviews an AI referral-prioritization service.

One scenario: when an external referral arrives with ambiguous patient identity and missing clinical evidence during high volume, the system must not merge records or assert clinical urgency; it should quarantine the item, present evidence and uncertainty to an authorized coordinator, and preserve audit history.

Tradeoffs include speed versus patient-matching assurance, rich model context versus minimum-necessary access, automated prioritization versus clinical oversight, and retention for audit versus privacy and deletion.

A high average model score cannot compensate for unsafe behavior in a critical cohort. Scenario priority follows consequence, not sample volume.

## Interview prompt

> Design and review an AI project-intelligence service that combines project-platform financials, ERP actuals, schedules, payroll summaries, estimating history, and documents. Executives want fast portfolio views, project managers need trustworthy explanations, security requires project isolation, the ERP may time out after accepting writes in a future phase, and vendors change APIs and models. Show how you elicit quality attributes, analyze tradeoffs, validate decisions, and facilitate the review.

## Worked answer

### 1. Establish business drivers and scope

I would clarify that the first scope is read-only project-risk decision support. Source systems remain authoritative. I would identify users, affected decisions, project access, operating periods, source freshness, business consequences, budget, team capacity, and future write aspirations.

### 2. Write prioritized scenarios

I would create six-part scenarios for peak portfolio latency, stale or incomplete source data, cross-project access, model-provider outage, ERP timeout after possible success, vendor API change, database recovery, AI citations/abstention, and cost growth.

Stakeholders rank importance and architectural difficulty. Security obligations and duplicate financial effects are hard constraints, not averaged scores.

### 3. Present architecture through scenarios

For each top scenario I would trace identity, ingestion, mappings, storage, retrieval, model, user interface, telemetry, people, and external effects. I would identify source-of-truth boundaries and the read-only permission envelope.

### 4. Identify tactics

I would use project-scoped authorization, governed mappings, versioned adapters, snapshot/freshness metadata, deterministic validation, citations and abstention, provider fallback to non-AI views, bounded queues and retries, reconciliation, progressive delivery, and restore/replay procedures.

### 5. Surface sensitivity and tradeoffs

Cache lifetime is sensitive for latency and freshness. Retrieval scope affects quality, privacy, and cost. Model threshold changes false alerts and missed risks. Synchronous validation affects consistency and availability. Provider abstraction affects portability and access to unique features.

### 6. Define evidence

I would run representative load tests, effective-access and prompt-injection tests, source-outage game days, contract tests, restore exercises, reconciliation tests, and frozen AI evaluations across project cohorts. Each claim has an evidence owner and due date.

### 7. Record review findings

A personal credential, missing project-level authorization, or inability to stop harmful output blocks launch. A manual schedule import for a bounded cohort might be conditionally accepted if freshness is visible, affected projects are constrained, fallback exists, and remediation expires.

### 8. Facilitate decisions

I would keep discussion in scenario language, ask domain and operations roles before vendor/tool advocacy, separate known facts from assumptions, and end each issue with a decision, owner, evidence, deadline, and launch impact.

### 9. Preserve context

Consequential choices become ADRs linked to scenarios and evidence. Material scope, model, data, action-authority, or dependency changes trigger focused re-review.

**One-line conclusion:** make architecture review a test of prioritized, measurable scenarios—then choose tactics by their combined effects, validate sensitive assumptions, and assign every residual risk to an owner and decision.

## References

- [Software Engineering Institute — Architecture Tradeoff Analysis Method](https://www.sei.cmu.edu/our-work/software-architecture/architecture-tradeoff-analysis-method-atam/)
- [Software Engineering Institute — Quality Attribute Workshop](https://www.sei.cmu.edu/our-work/software-architecture/quality-attribute-workshop/)
- [Software Engineering Institute Digital Library](https://insights.sei.cmu.edu/library/)
- [Google Site Reliability Engineering — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Google Site Reliability Workbook — Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [NIST SP 800-160 Vol. 1 Rev. 1 — Engineering Trustworthy Secure Systems](https://csrc.nist.gov/pubs/sp/800/160/v1/r1/final)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
