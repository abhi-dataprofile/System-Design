# Team topology, Conway's Law, cognitive load, and socio-technical boundaries

A technically elegant architecture can still fail if no team can understand, change, deploy, and operate its boundaries independently. System design is therefore also organization design.

Conway's Law observes that systems tend to reflect the communication structures of the organizations that build them. If every change requires finance, project operations, data engineering, security, infrastructure, and one vendor specialist to coordinate, the software will likely preserve that coupling. Conversely, splitting a monolith into many services without changing ownership or interaction patterns creates a distributed monolith: more network failure, but the same coordination bottleneck.

Team topology is not an org-chart exercise. It is the deliberate design of:

- durable ownership boundaries;
- team cognitive load;
- platform and subsystem responsibilities;
- interfaces between teams;
- conditions under which collaboration begins and ends;
- feedback loops that reveal when the organization and architecture no longer fit.

## Mental model: architecture is a graph of software and decision rights

For every important software boundary, ask:

1. Which business capability does it serve?
2. Which team owns its user outcome?
3. Can that team change and operate it without coordinating with many other teams?
4. Which data, policy, and operational decisions can it make?
5. Which dependencies are stable products or contracts?
6. Which dependencies require temporary discovery collaboration?
7. Is the team's cognitive load compatible with the scope?
8. What happens when ownership, personnel, or priorities change?

A useful socio-technical boundary contains related behavior, data semantics, operational responsibility, and decision authority. It exposes an explicit interface and hides unnecessary implementation detail.

**Core rule:** design the smallest set of boundaries that lets teams deliver and operate valuable outcomes with low coordination cost and clear accountability.

## When to use team-topology analysis

Use it when:

- delivery slows despite adding engineers;
- minor changes require many teams and approvals;
- incidents bounce between owners;
- services share databases or release schedules;
- a platform team becomes a ticket queue;
- domain teams duplicate infrastructure and security work;
- one specialist is required for every deployment or data correction;
- an FDE prototype needs durable ownership;
- mergers or reorganizations create overlapping responsibilities;
- microservices multiply without independent flow;
- AI systems combine product, data, model, security, and operations work with unclear authority.

Review topology when strategy or architecture changes. A team boundary that worked for one product stage may not fit higher scale, regulation, or automation.

## Conway's Law and the inverse maneuver

Conway's Law is descriptive, not a deterministic formula. Communication structures influence system shape because teams optimize for the paths available to them.

The inverse Conway maneuver deliberately creates team interactions that encourage the desired architecture. For example, if the target is a project-financial domain with a stable API, create a team with authority over the domain behavior, data contracts, deployment, and operation. Do not expect a stable domain boundary while ownership is split among application, database, integration, and operations silos.

Reorganization alone does not produce good architecture. Teams need:

- meaningful capability ownership;
- sufficient skills and capacity;
- control of the components and data contracts inside the boundary;
- stable interfaces to shared capabilities;
- production access and operational authority;
- outcome measures rather than component utilization goals.

## Team shapes

Use team shapes as reasoning tools, not mandatory labels.

### Outcome-aligned team

Owns a flow of value for a user or business capability. It should be able to discover, deliver, deploy, operate, and improve the capability with limited handoffs.

Examples:

- project financial control;
- estimating and opportunity decision support;
- dumpster dispatch and customer service;
- healthcare referral coordination.

The boundary should be durable enough for ownership but narrow enough for comprehension.

### Platform team

Provides internal products that reduce repeated cognitive load: deployment, identity integration, secrets, observability, data ingestion primitives, policy controls, model gateways, or evaluation infrastructure.

A platform succeeds when consuming teams can safely accomplish common work through understandable self-service interfaces. It is not merely an infrastructure group or approval desk.

### Enabling team

Temporarily helps another team learn a capability such as threat modeling, data contracts, SRE practices, accessibility, or AI evaluation. Its goal is to remove a capability gap, not become a permanent dependency.

### Complicated-subsystem team

Owns a subsystem requiring deep specialist knowledge that would overload outcome teams: optimization engines, GPU scheduling, clinical terminology, geometry processing, or highly specialized payroll compliance logic.

It should expose a stable product boundary so specialist complexity does not leak into every consuming team.

## Interaction modes

Choose the interaction mode explicitly.

### Service/product interaction

One team consumes another team's capability through a clear interface, documentation, support model, and service expectations. Use this for stable recurring dependencies.

### Collaboration

Teams work closely for a bounded period to discover a boundary, solve a novel problem, or integrate a difficult change. Collaboration is high bandwidth and expensive. Define an exit condition.

### Facilitation

An enabling team coaches another team until it can perform the capability independently. Success is reduced dependency on the enabling team.

Permanent collaboration across every release is a smell. It often indicates a misplaced boundary, unclear authority, or an internal product that lacks usability.

## Cognitive load

Cognitive load is the mental effort required to understand and operate a system.

### Intrinsic load

Complexity inherent in the domain: construction commitments and change orders, healthcare referrals, payroll rules, or distributed consistency.

### Extraneous load

Complexity introduced by poor tools, inconsistent environments, unclear ownership, bespoke deployment, duplicated schemas, or noisy alerts.

### Germane load

Effort spent learning and improving the domain and system.

Architecture and platforms should reduce extraneous load so teams can spend capacity on intrinsic and germane work. They cannot eliminate real domain complexity.

### Signals of overload

- large and growing ownership surface;
- many languages, databases, vendors, and deployment models;
- long onboarding time;
- high interrupt and support volume;
- repeated reliance on a few experts;
- shallow ownership of many services;
- frequent coordination and change queues;
- incidents caused by misunderstood dependencies;
- backlog dominated by maintenance and access requests;
- inability to explain failure and recovery paths.

Do not estimate cognitive load solely by service count. One well-encapsulated service may be easier than a single application with many unrelated domains and hidden jobs.

## Finding team and service boundaries

Start with business flow and change patterns, not an org chart.

Look for:

- related business decisions and invariants;
- authoritative data and semantic ownership;
- changes that occur together;
- workflows that require the same domain expertise;
- distinct availability, safety, or compliance needs;
- independent scaling or deployment needs;
- failure containment opportunities;
- high coordination edges;
- user feedback loops;
- ownership that can include build and run responsibility.

Boundaries are hypotheses. Validate them through delivery and incident evidence.

### Change-coupling test

If two components almost always change together, share transactional invariants, and require the same team, separating them may add little value. If one component changes for different reasons, needs different scaling or risk controls, and can expose a stable contract, separation may help.

### Data-ownership test

A team should own the meaning and write rules for data inside its domain. Other teams consume through contracts, replicated views, or governed products. Shared database writes destroy autonomy even if code is deployed as separate services.

### Failure test

Ask whether one team can detect, contain, communicate, and recover failures in its boundary. If recovery requires several teams to discover who owns state, the boundary is incomplete.

## Team APIs

Teams need explicit interfaces just as services do.

A team API can document:

- capability and supported use cases;
- product interfaces and contracts;
- service levels and support hours;
- ownership and escalation;
- onboarding and access;
- change/deprecation policy;
- cost or quota model;
- required consumer responsibilities;
- known limitations;
- feedback and roadmap process.

This does not replace human relationships. It prevents every interaction from requiring rediscovery.

## Platforms as internal products

A platform should reduce cognitive load through coherent capabilities:

- self-service environments and deployment;
- workload identity and secrets;
- networking and policy defaults;
- observability and incident hooks;
- queues, storage, databases, and backups;
- data ingestion and contract tooling;
- model gateways, prompt/model registry, and evaluation;
- cost attribution and guardrails;
- documentation and support.

Measure the consuming team's outcome:

- time to first safe deployment;
- lead time for common changes;
- adoption and retention;
- support burden;
- reliability and recovery;
- cognitive load and satisfaction;
- exception and escape-hatch use;
- cost per supported workload.

A portal without reliable underlying services is not a platform. A platform that requires a ticket for every action has not created self-service.

## Organizational coupling metrics

Use qualitative and quantitative evidence carefully:

- number of teams required for a common change;
- cross-team review and wait time;
- percentage of changes requiring coordinated deployment;
- ownership transfers per incident;
- dependency-related failed changes;
- pull requests crossing ownership boundaries;
- shared database or credential usage;
- platform ticket volume versus self-service completion;
- onboarding time and documentation gaps;
- on-call load and interrupts;
- concentration of knowledge and approvals;
- change failure and recovery performance.

Metrics are signals, not targets. Teams may game “number of dependencies” by hiding them or creating unstable abstractions.

## Socio-technical architecture

Represent people and decision rights beside technology:

```mermaid
flowchart TD
    B["Business capability"] --> T["Outcome-aligned team"]
    T --> S["Owned service and data"]
    T --> P["Platform products"]
    T --> C["Specialist subsystem"]
    E["Enabling team"] --> T
    S --> U["Users and outcomes"]
```

For each edge, state the interaction mode, contract, expected duration, and escalation. An unlabeled line often hides recurring coordination.

## Ownership and decision rights

A team boundary needs authority over:

- product prioritization within the capability;
- service and data contracts;
- deployment and release;
- operational response and recovery;
- technical debt and lifecycle;
- access requests within policy;
- cost and capacity within budget;
- vendor escalation for owned dependencies.

Enterprise policies still constrain teams. Autonomy means independent decisions inside explicit guardrails, not absence of governance.

## FDE engagement topology

An FDE team is often a temporary enabling and outcome-delivery unit. It brings high bandwidth across customer workflow, product, data, and engineering. The risk is that the FDE team becomes a permanent translation layer or sole owner.

Design the engagement topology:

### Discovery

FDEs collaborate with users and domain owners to map decisions, exceptions, authoritative data, and system constraints.

### Co-delivery

FDEs and the future internal owner build together. Platform and specialist teams expose reusable capabilities instead of absorbing the whole solution.

### Boundary formation

Decide which logic belongs in the core product, customer/domain configuration, shared platform, integration adapter, or local operational process.

### Capability transfer

Use facilitation, pairing, game days, reverse-shadowing, and decision records. Transfer deployment, access, incident, cost, and roadmap authority.

### Exit

The future owner operates without the FDE team. Remaining collaboration has a narrow purpose and end date. Product feedback returns through a defined channel rather than permanent bespoke code ownership.

## Core product versus customer-specific solution

FDE work often discovers requirements that are neither purely generic nor purely local.

Use these questions:

- Will multiple customers or domains need the capability?
- Is the behavior stable enough for a product contract?
- Does it encode customer-specific policy or data semantics?
- Who can test and support it?
- Does adding it to the core increase cognitive load for all teams?
- Can configuration express the variation without becoming a programming language?
- Is a plugin or adapter boundary safer?
- What is the migration and deprecation path?

Avoid copying an entire solution per customer. Also avoid forcing every local policy into the core product. Use stable extension points, governed configuration, and explicit ownership.

## AI system topology

Production AI spans:

- workflow and user experience;
- domain data and semantics;
- retrieval and indexing;
- model/provider access;
- evaluation and safety;
- runtime orchestration and tools;
- infrastructure and observability;
- incident and feedback operations.

Do not assign every dimension to one “AI team.” A useful split may be:

- outcome teams own the user decision and business consequence;
- data/domain teams own sources, semantics, quality, and access;
- an AI platform team provides gateways, deployment, tracing, registries, evaluation primitives, and policy enforcement;
- specialist teams own difficult inference, optimization, or safety subsystems;
- enabling teams coach evaluation and responsible use until outcome teams can operate safely.

The outcome team must not outsource correctness to the model platform. The platform can make safe practices easier; it cannot define whether a construction cost risk or clinical recommendation is correct.

## Boundary evolution

Use an explicit lifecycle:

1. **explore:** collaboration is acceptable while uncertainty is high;
2. **stabilize:** interfaces and ownership emerge;
3. **productize:** recurring capabilities receive contracts and self-service;
4. **scale:** ownership and operational boundaries are tested under growth;
5. **split or merge:** change patterns and cognitive load justify adjustment;
6. **retire:** transfer consumers and state, then remove the boundary.

Premature separation creates coordination overhead. Delayed separation overloads teams and slows independent change.

## Failure modes

### Org chart as architecture

**Failure:** services are divided according to current departments rather than business invariants and change patterns.

**Control:** model value flow, data ownership, change coupling, and failure boundaries first.

### Distributed monolith

**Failure:** many services share a database, release train, and coordinated ownership.

**Control:** consolidate where separation has no value or create true contracts, data ownership, and independent deployment.

### Platform ticket factory

**Failure:** the platform team manually fulfills requests and becomes the bottleneck.

**Control:** treat common capabilities as internal products with self-service, documentation, automation, and feedback.

### Outcome team owns everything

**Failure:** teams operate databases, identity, deployment, observability, model tooling, and domain logic independently, exceeding cognitive capacity.

**Control:** move reusable non-differentiating complexity into platform products.

### Platform owns the outcome

**Failure:** the platform team becomes responsible for domain correctness it cannot understand.

**Control:** outcome teams retain business decisions; platforms own enabling capabilities and contracts.

### Permanent enabling dependency

**Failure:** specialists attend every design and release indefinitely.

**Control:** define learning objectives, pair, codify practices, and exit through demonstrated capability.

### Permanent collaboration

**Failure:** two teams must meet for every change.

**Control:** redesign the boundary, clarify authority, or create a service/product interaction.

### Shared data ownership

**Failure:** multiple teams write the same tables or redefine metrics independently.

**Control:** declare authoritative ownership, use contracts, and provide governed read models.

### Specialist bottleneck

**Failure:** one person or subsystem team approves every use.

**Control:** create stable interfaces, documentation, supported defaults, and succession.

### Team API as bureaucracy

**Failure:** interface documentation becomes a substitute for responsive support and product quality.

**Control:** combine clear contracts with feedback, observability, and relationship-building.

### Reorganization without capacity

**Failure:** a team receives a broad domain but lacks skills, staffing, access, or authority.

**Control:** size boundaries to cognitive capacity and fund the transition.

### FDE forever

**Failure:** the FDE remains the only translator between users, vendor products, and engineering.

**Control:** name the durable owner early, co-deliver, form stable boundaries, and define exit evidence.

### Customer fork proliferation

**Failure:** each deployment creates bespoke code, releases, and operational knowledge.

**Control:** separate core product, extensions, configuration, adapters, and local process with explicit support boundaries.

### Central AI team bottleneck

**Failure:** every AI feature waits for one team while domain teams cannot evaluate or operate outcomes.

**Control:** provide platform primitives and enabling support; keep consequence ownership with outcome teams.

## Tradeoffs

- **Autonomy versus consistency:** local authority speeds domain change; shared standards reduce integration and operational risk.
- **Broad teams versus specialization:** broad ownership reduces handoffs; deep subsystems may require concentrated expertise.
- **Microservices versus coordination cost:** services can enable independent flow; too many boundaries multiply contracts and operations.
- **Platform abstraction versus transparency:** platforms reduce cognitive load; excessive abstraction can hide failure and cost.
- **Collaboration versus flow:** collaboration discovers good boundaries; permanent collaboration consumes capacity.
- **Central data control versus domain ownership:** central rules improve interoperability; domains understand meaning and quality.
- **Core product versus customization:** common product investment scales; local extensions fit unique workflows.
- **Stable teams versus changing strategy:** stability builds knowledge; boundaries must evolve as capabilities and load change.
- **Local optimization versus enterprise flow:** a team may move faster while shifting burden to consumers or platforms.
- **Explicit ownership versus resilience to personnel change:** ownership creates accountability; shared knowledge and exercised handoff prevent fragility.

## Construction example: organizing a project-intelligence capability

A contractor wants a project-intelligence product combining project-platform financials, ERP actuals, schedules, payroll summaries, estimating history, documents, and AI risk explanations.

### Poor topology

The first design assigns:

- integrations to IT;
- warehouse tables to data engineering;
- dashboards to business intelligence;
- prompts to an AI specialist;
- permissions to security;
- definitions to finance;
- user feedback to project operations;
- production support to whoever built the last change.

Every feature requires a meeting across all groups. Incidents bounce among teams. The AI specialist becomes the only person who understands retrieval and prompts. Nobody owns whether project managers make better decisions.

### Target topology

An outcome-aligned project-controls product team owns:

- project-manager workflow and risk-review experience;
- canonical project-risk read model;
- domain rules and user-visible metrics;
- service operation and outcome measurement;
- AI prompts/orchestration specific to the workflow;
- feedback, overrides, and roadmap.

Domain/data owners in finance, scheduling, payroll, and estimating own authoritative semantics and source contracts. They do not hand their databases to the outcome team.

A platform team provides:

- connector runtime;
- workload identity and secrets;
- queues, storage, deployment, and observability;
- data-contract and quality tooling;
- model gateway, tracing, evaluation harness, and cost controls.

A temporary enabling group coaches the outcome team in threat modeling, SLOs, AI evaluation, and incident exercises. It exits after the team demonstrates capability.

If schedule optimization requires specialized algorithms, a subsystem team exposes a versioned optimization service. It does not own project-manager workflow.

### Interaction design

- source-domain to outcome team: versioned data product/service contract;
- outcome team to platform: self-service product interaction;
- enabling group to outcome team: time-boxed facilitation;
- FDE to outcome team: bounded collaboration followed by reverse-shadow handoff;
- model provider: isolated behind the platform gateway.

### Boundary rules

ERP actuals and payment status remain authoritative. The project-intelligence service owns derived risk state and user feedback, not source financial facts. It can produce cited recommendations but cannot write financial or schedule changes in the first scope.

### Measuring improvement

The company tracks teams required per common change, cross-team wait time, platform self-service adoption, incident ownership transfers, source-contract failures, onboarding time, on-call interrupts, user outcome, and cognitive-load feedback.

A faster dashboard release is not sufficient if project managers still reconcile contradictory cost definitions manually.

## Healthcare operations variation

A health system builds referral-intelligence capability.

The referral outcome team owns coordinator workflow, derived work queues, feedback, and operation. Clinical/domain owners retain patient and clinical semantics. The EHR platform team provides governed interfaces and identity. An AI platform supplies model access, tracing, evaluation primitives, and safety controls. A clinical informatics enabling team temporarily helps define evaluations and human-review thresholds.

A separate specialist team may own medical terminology or patient-matching services. Those services expose stable contracts; they do not own the referral outcome.

No team may infer autonomy from technical ownership. Clinical authority, minimum-necessary access, audit, and escalation remain explicit. A handoff is incomplete until the receiving team can respond to unsafe recommendations, duplicate patients, source outages, and model changes without the original builders.

## Interview prompt

> A construction company built an AI project-risk pilot by combining its ERP, project-management platform, schedules, payroll, estimating data, and documents. The pilot works, but every change requires IT, data engineering, finance, security, one AI engineer, and an external FDE. Incidents bounce between teams, the AI engineer owns all prompts and evaluations, and nobody owns the project-manager outcome. Redesign the team topology and system boundaries so the product can scale safely.

## Worked answer

### 1. Start from the value flow

I would define the outcome as helping project managers identify and resolve schedule-cost risk with cited evidence. The product boundary is not “the dashboard” or “the model”; it is the end-to-end review workflow and derived risk state.

### 2. Create durable outcome ownership

A project-controls product team owns the user workflow, derived read model, domain-specific orchestration, service operation, feedback, and outcome metrics. It has authority to deploy, stop, recover, and prioritize the capability inside enterprise guardrails.

### 3. Preserve domain ownership

Finance owns actual-cost and payment semantics; scheduling owns schedule versions and data dates; payroll owns labor records; estimating owns estimate structure. Each exposes governed contracts or data products. The outcome team does not write their source tables.

### 4. Move reusable complexity to platforms

The platform team provides connector execution, workload identity, queues, storage, deployment, telemetry, data-contract tooling, model gateway, evaluation primitives, and cost controls through self-service products. It does not decide whether a project risk is correct.

### 5. Isolate specialist complexity

If retrieval, optimization, or terminology requires deep specialization, a subsystem team exposes a stable interface. The goal is to keep specialist complexity out of every outcome-team change.

### 6. Make enabling work temporary

Security, SRE, and AI-evaluation specialists facilitate the outcome team through threat modeling, SLO design, game days, and evaluation construction. Exit criteria include the outcome team independently running releases, evaluations, incidents, and recovery.

### 7. Define interaction modes

Stable dependencies use product/service contracts. Novel source integration begins with bounded collaboration and exits when the contract is proven. Enabling relationships have learning goals and dates. Permanent multi-team release meetings trigger boundary review.

### 8. Control cognitive load

I would inventory the team's domains, services, vendors, technologies, interrupts, and decisions. Standard platform capabilities remove extraneous load. If project financial and schedule workflows change independently or overload the team, split along validated business and data boundaries—not arbitrary service count.

### 9. Transition the FDE

The FDE co-delivers with the durable owner, records architecture and decisions, pairs on operations, then reverse-shadows deployments, incident response, evaluation, access change, and recovery. Temporary credentials and bespoke ownership are removed after stabilization.

### 10. Measure flow and outcomes

I would track teams per change, coordination wait, change coupling, incident transfers, platform self-service, onboarding, support load, reliability, data quality, AI evaluation, user adoption, and whether project managers resolve risks earlier. The topology is adjusted when evidence shows overload or persistent coupling.

**One-line conclusion:** align teams to business outcomes and authoritative data, use platforms and specialist services to reduce cognitive load, and make collaboration temporary so system boundaries support independent flow and accountable operation.

## References

- [Melvin Conway — How Do Committees Invent?](https://www.melconway.com/Home/Committees_Paper.html)
- [Martin Fowler — Conway's Law](https://martinfowler.com/bliki/ConwaysLaw.html)
- [Team Topologies](https://teamtopologies.com/)
- [Team Topologies — Key Concepts](https://teamtopologies.com/key-concepts)
- [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/)
- [Google Site Reliability Engineering — Organizational Structures That Work](https://sre.google/sre-book/organizational-structures/)
- [Google Site Reliability Engineering — Service Ownership](https://sre.google/sre-book/service-ownership/)
- [DORA](https://dora.dev/)
