# Architecture fitness functions, continuous conformance, and evolutionary architecture

An architecture review captures intent at one point in time. Production systems immediately begin to diverge:

- dependencies are added;
- APIs and schemas change;
- teams bypass abstractions;
- privileges expand;
- queues and databases receive different workloads;
- vendor behavior changes;
- model, prompt, retrieval, and tool versions evolve;
- emergency exceptions remain after the emergency;
- business processes outgrow original assumptions.

Architecture fitness functions turn important architectural characteristics into repeatable evidence. They do not prove that an architecture is universally “good.” They test whether a system remains inside a declared operating envelope while it changes.

Evolutionary architecture combines these feedback mechanisms with incremental, reversible change. The objective is neither rigid conformance nor uncontrolled experimentation. It is guided change: teams can evolve the system while important qualities, boundaries, and obligations remain visible and enforceable.

## Mental model: architecture is a continuously tested set of invariants and hypotheses

Start with a traceable chain:

1. **Business outcome:** what valuable decision or workflow must remain possible?
2. **Quality-attribute scenario:** under which stimulus and environment, what response is acceptable?
3. **Architectural characteristic:** which property makes that response possible?
4. **Invariant or hypothesis:** what must remain true, or what do we expect to be true?
5. **Fitness function:** how will we repeatedly evaluate it?
6. **Enforcement and response:** warn, block, degrade, escalate, or start remediation.
7. **Owner and review trigger:** who interprets the result and when should the rule change?

Examples:

- Outcome: project managers see only their authorized projects.
- Invariant: every retrieval, cache, search, and generated output is constrained by effective project entitlement.
- Fitness functions: static policy checks, permission integration tests, production access analytics, and adversarial cross-project evaluations.

Another example:

- Outcome: an invoice is not posted twice.
- Invariant: every external posting has a stable business operation identity and uncertain outcomes are reconciled before retry.
- Fitness functions: contract tests, fault injection, duplicate-state reconciliation, and production invariants on external identifiers.

**Core rule:** automate the smallest reliable evidence that protects an important characteristic, then pair it with human interpretation where business meaning cannot be reduced to code.

## When to use fitness functions

Use them when:

- architecture decisions must survive frequent change;
- many teams contribute to a shared platform or domain;
- important boundaries can be mechanically detected;
- regulated or sensitive systems need continuous evidence;
- migration requires old and new paths to coexist;
- a platform offers paved roads and exceptions;
- reliability, security, data, or cost assumptions are likely to drift;
- AI behavior changes through models, prompts, tools, retrieval, or data;
- a design review identified sensitivity or tradeoff points;
- repeated incidents show documentation is not enough.

Do not automate a rule merely because it is easy to measure. A fitness function should connect to a meaningful quality, risk, or decision.

## What a fitness function is

A fitness function is an objective evaluation of an architectural characteristic.

It may be:

- a unit or architecture test;
- a dependency or source-code rule;
- an API/schema compatibility check;
- an infrastructure policy;
- an identity and entitlement assertion;
- a performance or capacity test;
- an SLO or error-budget signal;
- a data-quality and reconciliation rule;
- a recovery exercise;
- a cost or concentration threshold;
- an AI evaluation;
- a manual but repeatable review with explicit evidence.

“Objective” means the method and result are defined, not that every threshold is timeless or value-free.

## Categories of fitness functions

### Atomic versus holistic

An **atomic** fitness function examines one characteristic in one boundary:

- domain code may not import a vendor SDK;
- a storage bucket may not allow public access;
- a schema change must remain backward compatible;
- an AI tool call must require a scoped authorization token.

A **holistic** fitness function evaluates an end-to-end property:

- a project user cannot retrieve another project's source or generated content;
- a database restore and event replay reconstruct consistent workflow state;
- a model-provider outage preserves deterministic source views;
- an invoice timeout does not produce duplicate ERP state.

Atomic tests are fast and local. Holistic tests find interaction failures that local checks miss.

### Static versus dynamic

**Static** checks evaluate code, configuration, dependency graphs, infrastructure plans, schemas, policies, or artifacts without executing the production behavior.

**Dynamic** checks exercise a running system or observe production:

- latency under representative load;
- fault injection;
- restore and failover;
- entitlement tests;
- data reconciliation;
- canary behavior;
- AI evaluations against deployed versions.

Static checks are early and cheap; dynamic checks see runtime reality.

### Triggered versus continuous

A check can run:

- on every code or configuration change;
- during build or deployment;
- on a schedule;
- continuously from telemetry;
- before a release or expansion;
- after a vendor/model/schema change;
- during a game day;
- when an incident invalidates an assumption.

Match cadence to how quickly the characteristic can drift and how severe undetected drift would be.

### Automated versus manual

Some qualities require judgment:

- whether a new capability belongs in the core product;
- whether an explanation supports a real construction decision;
- whether a clinical workflow remains safe;
- whether an exception's compensating control is adequate.

Make manual evaluations repeatable: define participants, evidence, decision criteria, owner, date, and next trigger.

## Selecting what to protect

Do not create hundreds of controls before identifying architectural significance. Prioritize:

- hard legal, contractual, safety, security, and privacy obligations;
- irreversible or externally visible side effects;
- authoritative data and identity boundaries;
- high-consequence quality scenarios;
- known sensitivity and tradeoff points;
- past incident causes;
- expensive-to-reverse choices;
- shared-platform blast radius;
- likely drift;
- assumptions with weak evidence.

A fitness-function portfolio should be intentionally small enough to understand and maintain.

## Structure and dependency fitness

Examples:

- domain modules cannot depend on infrastructure or vendor adapters;
- only the finance domain can write posted financial state;
- services cannot write another service's database;
- shared libraries have bounded responsibilities and version policy;
- cyclic dependencies are rejected;
- unsupported runtimes and libraries are blocked;
- customer-specific code cannot enter the core without an approved extension boundary;
- deployment units have named owners and service metadata.

Tools can analyze imports, packages, repositories, service catalogs, infrastructure graphs, and runtime calls. Static structure does not prove operational decoupling; include deployment and data ownership.

### Example pseudocode

```text
assert domain_layer does_not_depend_on vendor_sdk
assert only finance_adapter may_call ERP_posting_api
assert every production_service has owner, data_classification, runbook, and SLO
assert no service writes tables owned_by another_domain
```

The syntax is less important than the invariant and ownership.

## API and event fitness

Check:

- schema compatibility;
- required and prohibited fields;
- versioning and deprecation;
- idempotency contract;
- authentication and authorization metadata;
- pagination, ordering, and error semantics;
- consumer-driven expectations;
- event ownership and source;
- duplicate, delayed, and reordered delivery behavior;
- maximum payload and data classification;
- observability correlation and operation identity.

A schema can be backward compatible yet semantically breaking. Pair machine compatibility with semantic contract review and production comparison.

## Data fitness

Data fitness functions can protect:

- authoritative source and field ownership;
- canonical identity mapping;
- completeness and validity;
- referential integrity;
- uniqueness and duplicate detection;
- freshness and data-date;
- amount/count reconciliation;
- lineage and source version;
- retention and deletion;
- access and masking;
- reproducible backfill and replay;
- distribution or cohort changes.

Avoid declaring quality from one aggregate percentage. Show affected entities, business consequence, and uncertainty.

### Reconciliation as architecture evidence

For financial or operational state, compare independent evidence:

- source count and target count;
- amount totals by project, vendor, date, or status;
- missing and extra identifiers;
- state-transition legality;
- external operation identifiers;
- late corrections and canceled records.

Reconciliation turns “pipeline succeeded” into “business state is accounted for.”

## Security and privacy fitness

Examples:

- no public storage or unrestricted ingress;
- federated human identity and workload identity are required;
- production secrets are not embedded in code or images;
- privileges match approved resource/action scopes;
- cross-project and cross-tenant access tests pass;
- sensitive fields do not enter logs, prompts, or lower environments;
- encryption and key policies match data class;
- break-glass access is time-bound and alerted;
- dependencies and artifacts meet provenance policy;
- retention and deletion execute across primary, derived, cache, and vendor copies;
- exceptions expire.

Security scanners generate findings, not business decisions. Prioritize by reachable exposure and consequence, and verify effective behavior.

## Reliability and operational fitness

Examples:

- SLO and error-budget state;
- dependency timeout and circuit-breaker policy;
- bounded retry and backoff;
- queue age, depth, poison-message handling, and replay;
- saturation and capacity headroom;
- alerts route to an owner and link to an actionable runbook;
- restore and failover meet declared objectives;
- game-day scenarios complete;
- external side effects reconcile after uncertain outcomes;
- kill switches and degraded modes work.

A dashboard is not a fitness function unless it has a threshold, owner, interpretation, and response.

## Performance and scalability fitness

Protect user scenarios rather than isolated benchmarks:

- percentile latency at the user boundary;
- successful throughput under representative mix;
- snapshot freshness and completeness;
- saturation and downstream protection;
- tenant fairness;
- cold-start or scale-up behavior;
- recovery after burst;
- cost under load.

Tests should include realistic data size, skew, concurrency, cache state, dependency limits, and failure. A synthetic empty database can produce misleading confidence.

## Cost and sustainability fitness

Examples:

- unit cost per project, invoice, document, user, patient, or model call;
- budget and forecast variance;
- idle and unattached resources;
- license utilization;
- storage and retention growth;
- egress and cross-region cost;
- retry/reprocessing amplification;
- provider concentration;
- cost-to-value threshold for expensive AI paths.

Cost controls need context. Blocking a legitimate recovery replay because it exceeds a daily budget can worsen an incident. Use emergency policy and post-event review.

## AI fitness

AI behavior is an architectural characteristic because models, data, retrieval, tools, and policy interact.

### Offline evaluation

Use versioned, representative datasets to evaluate:

- task quality;
- groundedness and citation support;
- abstention and escalation;
- structured-output validity;
- tool selection and arguments;
- policy compliance;
- difficult cohorts;
- adversarial and prompt-injection behavior;
- latency and cost.

### Online evidence

Monitor:

- input and cohort changes;
- retrieval coverage and freshness;
- source-citation validity;
- human override and correction;
- tool-call success and denial;
- abstention;
- downstream outcome where measurable;
- latency, cost, and provider errors;
- incidents and user feedback.

### Action fitness

For agentic actions, continuously assert:

- model never directly holds broad system credentials;
- policy validates actor, resource, action, and context;
- operation IDs are stable;
- transaction limits and approval gates apply;
- side effects are auditable and reconcilable;
- kill switch is independent of the model/provider;
- unauthorized or unsupported actions are denied.

A model benchmark cannot replace these controls.

## Composite fitness and local optimization

One metric can improve while the system worsens.

Examples:

- lower latency through caching worsens freshness and revocation;
- higher AI recall increases false alarms and review burden;
- more retries improve isolated success but overload dependencies;
- smaller services increase deployability but raise cognitive and operational load;
- longer retention improves audit but worsens privacy and cost.

Use a small scorecard of competing qualities rather than one composite grade. Hard obligations remain gates.

## Enforcement modes

### Inform

Publish evidence for local decision-making. Use when a rule is new, uncertain, or advisory.

### Warn

Allow change but create a visible, owned finding. Useful during migration.

### Require review

Route context-dependent or high-impact deviations to appropriate owners.

### Block

Prevent reliably detectable, unacceptable states: public sensitive storage, missing required owner, known breaking contract, or forbidden privilege.

### Degrade or contain

At runtime, disable an AI feature, reject writes, isolate a tenant, reduce traffic, or switch to a safe fallback.

### Auto-remediate

Use only when the repair is well understood and reversible. Record the action and preserve evidence.

Graduated enforcement helps adoption. A permanent warning that nobody resolves is not governance.

## Exceptions

A fitness function should understand approved exceptions without making them invisible.

An exception includes:

- exact invariant and scope;
- reason and alternatives;
- affected assets and environments;
- compensating controls;
- owners;
- start and expiry;
- monitoring;
- remediation milestones;
- approval;
- evidence for closure or renewal.

Tests should fail or alert when the exception expires or scope expands. Avoid global suppression flags.

## Evidence freshness and provenance

For each result, record:

- fitness-function version;
- system/artifact/model version;
- environment and cohort;
- input dataset or scenario;
- execution time;
- result and raw evidence location;
- owner;
- expiry or next required run.

A restore test from a year ago does not prove current recoverability. A model evaluation before a retrieval-index change may no longer apply.

## Evolutionary architecture

Evolutionary architecture favors incremental change across multiple dimensions while preserving important fitness.

### Incremental change

Prefer small, observable steps:

- expand/contract schema migration;
- adapter version coexistence;
- shadow reads and writes;
- cohort or tenant migration;
- canary release;
- strangler replacement;
- feature flags;
- parallel comparison;
- reversible configuration;
- forward recovery for durable state.

### Guided change

Fitness functions define the acceptable envelope. Teams can change implementation freely while invariants continue to hold.

### Multiple dimensions

Evolution includes:

- technical structure;
- data and semantics;
- security and privacy;
- operations;
- team ownership;
- vendor and cost;
- AI behavior;
- user workflow.

Changing code without changing ownership or runbooks may not be a successful evolution.

### Last responsible moment

Delay expensive-to-reverse decisions until evidence is sufficient, but do not postpone necessary boundaries. Use interfaces, experiments, and staged commitments to preserve options.

## Fitness-function lifecycle

Every function can become obsolete or harmful.

Track:

- purpose and linked scenario;
- owner and consumers;
- false positives/negatives;
- execution cost and duration;
- remediation behavior;
- exceptions;
- last useful decision;
- review date;
- retirement condition.

Remove rules that no longer protect a meaningful characteristic. Update thresholds when workload, consequence, or economics changes. Preserve decision history.

## Operating model

### Product/domain teams

Own outcome-specific fitness, data semantics, and remediation inside their services.

### Platform teams

Provide reusable test, policy, telemetry, identity, deployment, and evaluation capabilities. They should not define domain correctness.

### Security, privacy, reliability, and architecture

Define cross-enterprise invariants, advise on scenarios, review exceptions, and analyze systemic trends.

### Business owners

Define consequences and accept residual risk where permitted.

### FDEs

Translate discovered workflow constraints into scenarios and initial fitness functions, then transfer ownership, interpretation, and remediation to durable teams.

## Failure modes

### Measuring what is easy

**Failure:** code coverage and linting are green while authorization, reconciliation, and recovery remain untested.

**Control:** derive functions from prioritized quality scenarios and incidents.

### Architecture tests as style rules

**Failure:** teams equate package naming with architecture fitness.

**Control:** protect business-significant boundaries, data ownership, and operational characteristics.

### Static-only confidence

**Failure:** source structure passes while runtime calls, shared data, or manual steps violate intent.

**Control:** combine static, dynamic, observed, and holistic evidence.

### Flaky gates

**Failure:** unreliable tests train teams to retry or bypass controls.

**Control:** isolate causes, quarantine with owner/expiry, and measure false results.

### One universal threshold

**Failure:** all services receive the same latency, availability, or recovery rule regardless of consequence.

**Control:** parameterize by capability, tier, cohort, and scenario.

### Composite score hides blockers

**Failure:** strong average fitness compensates for a critical privacy or duplicate-action failure.

**Control:** preserve hard gates and show dimensions separately.

### Dashboard without action

**Failure:** drift is visible but unowned.

**Control:** attach threshold, owner, response, escalation, and expiry.

### Global suppression

**Failure:** one exception disables protection across systems.

**Control:** scope exceptions narrowly and fail on expansion or expiry.

### Local optimization

**Failure:** a team improves its metric while shifting cost or risk downstream.

**Control:** include end-to-end and competing quality measures.

### Production telemetry as a test dataset

**Failure:** sensitive data is copied or retained without authorization for evaluation.

**Control:** minimize, authorize, de-identify where appropriate, control access, and define retention.

### AI evaluation staleness

**Failure:** prompts, retrieval, tools, or provider behavior change without rerunning relevant evaluation.

**Control:** version the behavior stack and trigger evaluation on material changes.

### Policy blocks learning

**Failure:** early rigid gates prevent experiments needed to discover the right architecture.

**Control:** use sandboxed trials, staged enforcement, and explicit production boundaries.

### Never retiring rules

**Failure:** obsolete functions slow delivery and preserve accidental architecture.

**Control:** review usefulness, ownership, and retirement triggers.

### Fitness without remediation capacity

**Failure:** findings accumulate faster than teams can act.

**Control:** prioritize by consequence, fund remediation, and reduce noisy checks.

## Tradeoffs

- **Fast feedback versus fidelity:** static checks run early; end-to-end exercises better represent reality but cost more.
- **Strict enforcement versus experimentation:** hard gates protect invariants; bounded sandboxes preserve learning.
- **Local autonomy versus enterprise consistency:** domain teams know context; cross-cutting rules prevent systemic exposure.
- **Coverage versus maintainability:** more functions detect more drift; too many become noisy and stale.
- **Stability versus evolution:** invariant boundaries protect outcomes; accidental constraints should change.
- **Rich telemetry versus privacy and cost:** observation aids conformance; collection must be minimized and governed.
- **Production realism versus test safety:** live evidence is valuable; fault injection and sensitive data need containment.
- **Single threshold versus contextual tiers:** uniform rules are simple; consequence-aware targets are more meaningful.
- **Automatic remediation versus operator control:** automation shortens exposure; incorrect repair can amplify impact.
- **Portability versus native optimization:** abstraction preserves options; provider-specific features may improve quality or cost.
- **AI quality versus latency/cost:** larger models and context may improve some cases while harming responsiveness and economics.
- **Reversibility versus speed:** staged change reduces blast radius; coexistence adds temporary complexity.

## Construction example: evolving a project-intelligence service

A contractor operates a project-intelligence service that reads project-platform financials, ERP actuals, schedule versions, payroll summaries, estimating history, and documents to produce cited risk summaries.

### Architecture intent

- source systems remain authoritative;
- project access applies across data, retrieval, cache, and output;
- mappings are governed;
- data freshness and coverage are visible;
- AI output is a proposal;
- external writes are prohibited in the current phase;
- service degradation preserves deterministic source views;
- every production component has owner, SLO, runbook, and cost attribution.

### Fitness portfolio

#### Structure

- domain risk policy cannot import vendor SDKs;
- vendor adapters cannot write derived risk state directly;
- only approved modules can call source APIs;
- every service and scheduled job has ownership metadata.

#### Contracts

- source schemas remain compatible;
- semantic contract tests cover project, vendor, commitment, cost code, amount, status, and data date;
- deprecation dates and versions are visible;
- webhook duplicates and reordering are tested.

#### Data

- source and analytical counts reconcile by project and extraction;
- amounts reconcile within declared transformation semantics;
- unresolved identity mappings quarantine affected records;
- freshness and completeness are project-visible;
- late corrections and replay are reproducible.

#### Security

- effective-permission tests attempt cross-project access through API, search, vector retrieval, cache, and generated answer;
- workload identities have read-only source scopes;
- sensitive content is excluded from inappropriate logs;
- temporary access expires.

#### Reliability

- source outage preserves labeled last-known state and disables unsupported conclusions;
- queue backlog and recovery meet the scenario;
- database restore plus replay is exercised;
- model-provider failure falls back to source views;
- kill switch disables AI behavior independently.

#### AI

- evaluation runs on changes to model, prompt, tool, retrieval, policy, or index construction;
- citation support, abstention, structured output, project scoping, difficult cohorts, latency, and cost are measured;
- online overrides and unsupported-answer reports are reviewed.

#### Cost

- unit cost per processed project and risk review is tracked;
- reprocessing and retries have bounds;
- storage and document retention growth are forecast.

### Evolving toward write actions

Leadership later wants the service to create a project task when an approved risk is accepted.

The team does not simply grant write credentials. It adds:

- a new quality scenario for timeout after possible success;
- a policy service validating actor, project, action, and state;
- stable operation identity;
- human approval and transaction limits;
- idempotency or lookup/reconciliation;
- audit and compensation;
- sandbox fault injection;
- a cohort canary;
- runtime duplicate/missing-effect reconciliation;
- an independent kill switch.

Fitness functions guide the expansion and prevent read-only assumptions from silently disappearing.

## Healthcare operations variation

A referral assistant reads EHR and external referral information and suggests queue priority to authorized coordinators.

Fitness functions cover patient matching, minimum-necessary access, source freshness, difficult clinical cohorts, evidence citation, abstention, human override, audit, downtime operation, deletion, and model-change regression.

An architecture rule that “the model cannot close a referral” is protected through tool permissions, policy validation, integration tests, audit queries, and runtime alerts. A code convention alone is insufficient.

Changes to clinical data sources, terminology services, model, prompt, retrieval, or authority trigger relevant evaluations and clinical review.

## Interview prompt

> An AI project-intelligence service passed an architecture review six months ago. Since then, teams added a new model provider, cached project summaries, introduced a second ERP adapter, and allowed one customer-specific workflow. Project access, data freshness, duplicate prevention, AI citations, cost, and recovery are important. Design a portfolio of architecture fitness functions and an evolutionary change process that detects drift without blocking useful delivery.

## Worked answer

### 1. Reconstruct intent

I would restate prioritized scenarios and invariants: project isolation, source authority, visible freshness/coverage, no duplicate external effects, evidence-backed AI, recoverability, bounded cost, and clear core-versus-customer extension boundaries.

### 2. Choose a small portfolio

I would combine:

- static dependency and ownership tests;
- API/schema and semantic contract tests;
- infrastructure/identity policy;
- effective cross-project access tests;
- data reconciliation and freshness checks;
- source/model outage game days;
- restore/replay exercises;
- AI evaluations triggered by behavior-stack changes;
- runtime SLO, cost, override, citation, and reconciliation evidence.

Hard access and action invariants block changes. Lower-confidence or new rules begin in inform/warn mode.

### 3. Trace every function

Each function links to a scenario, architectural decision, owner, enforcement, exception mechanism, evidence freshness, and remediation. I would not add checks merely because a tool supports them.

### 4. Address the cache

Static configuration verifies scoped keys and bounded retention. Dynamic tests attempt cross-project retrieval and revocation. Runtime evidence compares freshness and authorization failures. Cache TTL is a sensitivity point across latency, freshness, privacy, and cost.

### 5. Address the second adapter

The adapter must implement the canonical contract, pass semantic and fault tests, preserve operation identity, and support reconciliation. Shadow comparison validates old/new interpretation before migration.

### 6. Address the new model provider

Versioned evaluations cover citation, abstention, structured outputs, difficult cohorts, latency, cost, and adversarial behavior. Provider outage verifies fallback. The gateway preserves authorization and telemetry, but provider-specific differences remain visible.

### 7. Address customer-specific workflow

I would enforce a supported extension boundary: configuration, plugin, or adapter with ownership and tests. Customer code cannot import core internals. If repeated customer needs emerge, product review decides whether to promote the capability.

### 8. Evolve incrementally

Use shadowing, canaries, feature flags, cohort migration, compatibility, and forward recovery. Expansion from recommendation to action requires new scenarios and fitness functions rather than reuse of read-only approval.

### 9. Govern exceptions and rule health

Exceptions are scoped and expiring. I would measure false positives, execution time, bypass, remediation age, and whether each function still informs decisions. Obsolete checks are revised or retired.

### 10. Review end-to-end outcomes

I would periodically verify that project managers receive authorized, current, supported evidence and that recovery and cost remain acceptable. Green local tests cannot compensate for a broken user workflow.

**One-line conclusion:** encode the few architectural characteristics that protect real outcomes, combine early structural checks with runtime and business evidence, and evolve through small changes whose fitness is continuously revalidated.

## References

- [Thoughtworks — Evolutionary Architecture](https://www.thoughtworks.com/insights/books/building-evolutionary-architectures)
- [Martin Fowler — Evolutionary Architecture](https://martinfowler.com/articles/evodb.html)
- [ArchUnit User Guide](https://www.archunit.org/userguide/html/000_Index.html)
- [Open Policy Agent documentation](https://www.openpolicyagent.org/docs/latest/)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [Google Site Reliability Engineering — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Google Site Reliability Workbook — Production Readiness Reviews](https://sre.google/workbook/production-readiness/)
- [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
