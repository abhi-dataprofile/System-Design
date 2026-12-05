# Application portfolio rationalization, dependency mapping, and technical debt governance

Most enterprises do not suffer from a shortage of application lists. They suffer from lists that cannot answer operational questions:

- Which business capabilities depend on this application?
- What breaks if it is unavailable or changed?
- Which system owns the truth?
- Who uses it, pays for it, supports it, and can approve retirement?
- Which “temporary” integration has become critical?
- Is the system merely old, or is it creating material risk and delivery drag?
- Can the organization reconstruct, migrate, or retire it safely?

Application portfolio rationalization connects business capability, technology, cost, risk, and change. Dependency mapping reveals how the portfolio behaves at runtime. Technical-debt governance turns known weaknesses into explicit decisions rather than a permanent backlog.

## Mental model: manage a living graph of capabilities, systems, dependencies, and obligations

Treat the portfolio as a versioned graph, not a spreadsheet of products.

- **Business capabilities** explain why technology exists.
- **Applications and services** implement those capabilities.
- **Data products and stores** hold business state and evidence.
- **Interfaces and jobs** move state or trigger effects.
- **People, vendors, and teams** own, operate, or depend on components.
- **Infrastructure and external providers** supply runtime foundations.
- **Policies, contracts, and recovery objectives** constrain operation.
- **Debt items** describe gaps between the current state and an intentional target.

A node matters because of the paths that pass through it. A small nightly script may be more critical than an expensive platform if payroll, billing, or patient referrals silently depend on it.

Portfolio rationalization is not “delete old software.” It is a repeated decision process:

1. discover the current state;
2. validate dependencies and ownership;
3. evaluate business fitness, technical fitness, cost, and risk;
4. choose an action;
5. migrate, contain, invest, consolidate, or retire;
6. verify that expected dependencies and costs actually disappear.

**Core rule:** prioritize systems by capability importance, dependency exposure, and change friction—not age, license cost, or architectural elegance alone.

## When to use portfolio rationalization

Use it when:

- mergers or acquisitions create overlapping systems;
- license renewals or vendor end-of-support dates approach;
- cloud or data-center migration is planned;
- incidents reveal unknown dependencies;
- teams duplicate data and workflow across SaaS products and spreadsheets;
- modernization investment must be prioritized;
- security or compliance cannot identify owners, data flows, or unsupported components;
- AI initiatives need authoritative data and governed integration paths;
- operating costs grow without clear capability value;
- retirement projects repeatedly fail because hidden consumers appear.

Run it continuously at a small scale and intensively around material triggers. A once-a-year inventory decays too quickly to support production decisions.

## Define the units correctly

### Business capability

A capability is what the organization must be able to do, independent of a specific process or product: manage project commitments, dispatch containers, schedule labor, process referrals, bill customers, or manage identity.

### Application

An application is a deployed product or bounded system used to deliver one or more capabilities. Decide whether separately operated modules count as one application or several, and apply that rule consistently.

### Service

A service is an independently operated technical or business interface with an owner and contract. A microservice list alone is too granular for executive portfolio decisions but may be necessary for dependency and recovery analysis.

### Integration

An integration includes APIs, webhooks, queues, file transfers, database links, manual exports, robotic automation, email parsing, and scheduled jobs. Manual spreadsheet steps are dependencies when the workflow requires them.

### Technical debt item

A debt item is a deliberate or inherited gap that increases future change cost, operational exposure, or constraint. It must state the consequence and affected capability. “Old code” is not a useful debt item. “Unsupported library prevents security patching in the payment adapter and blocks deployment upgrades” is.

## Minimum portfolio record

Each production application should have evidence-backed fields:

- unique portfolio ID and names/aliases;
- business capabilities and critical workflows supported;
- accountable business owner and technical/service owner;
- user groups, locations, tenants, and approximate usage evidence;
- lifecycle state and target disposition;
- system-of-record responsibilities;
- data classifications, retention, and residency;
- upstream and downstream dependencies;
- authentication, authorization, and service identities;
- availability, recovery, and continuity expectations;
- deployment/runtime environment;
- vendor, contract, renewal, support, and end-of-life dates;
- run cost and material variable-cost drivers;
- security, privacy, audit, and regulatory obligations;
- operational health, incidents, changes, and support load;
- export, migration, archive, and deletion method;
- documentation confidence and last validation date.

Unknown values are useful findings. Represent them explicitly rather than inventing confidence.

## Evidence hierarchy

Portfolio data becomes unreliable when interviews and self-reported forms are treated as complete truth. Combine:

1. owner declarations and process walkthroughs;
2. identity-provider sign-ins and entitlement records;
3. endpoint, network, DNS, certificate, and cloud inventory;
4. source repositories, deployment pipelines, artifact registries, and infrastructure state;
5. API gateway, queue, file-transfer, job-scheduler, and integration-platform records;
6. tracing, logs, metrics, database connections, and egress evidence;
7. finance, procurement, contracts, and license assignment;
8. support tickets, incidents, recovery tests, and change history;
9. data lineage, query history, report usage, and export jobs;
10. controlled shutdown, traffic blocking, or consumer-confirmation tests.

Every relationship should carry source, observation time, confidence, and owner. “No traffic observed for 30 days” does not prove there is no quarterly close dependency.

## Dependency mapping

Map multiple dependency types because they fail differently.

| Dependency | Example | Key failure question |
|---|---|---|
| Runtime request | API calls ERP for project cost | What happens on timeout or version change? |
| Asynchronous event | Webhook starts invoice processing | Can events duplicate, delay, or reorder? |
| Data | Dashboard queries warehouse table | What is the source of truth and freshness? |
| Identity | SaaS relies on SSO and group sync | Can users authenticate and be deprovisioned? |
| Scheduled/batch | Night job exports payroll file | What calendar and replay semantics apply? |
| Manual operational | Coordinator uploads spreadsheet | Who performs it and how is failure detected? |
| Organizational | One specialist knows mapping rules | What happens when that person is unavailable? |
| Contractual/vendor | Provider hosts critical records | What support, exit, and change rights exist? |
| Infrastructure | Services share cluster or network | What is the correlated blast radius? |
| Semantic | Systems interpret “committed cost” differently | Can records reconcile without losing meaning? |

### Logical versus observed maps

Maintain both:

- **declared map:** intended architecture and contracts;
- **observed map:** telemetry and runtime evidence;
- **reconciled map:** accepted current state, with discrepancies queued for investigation.

Observed traffic can include unauthorized or obsolete paths. Declared architecture can omit manual work and shadow systems. Neither is sufficient alone.

### Direction and criticality

Record direction, protocol, identity, data class, frequency, volume, latency/freshness need, retry behavior, and failure consequence. Distinguish:

- **hard dependency:** the capability cannot proceed;
- **degraded dependency:** the capability continues with reduced quality or manual work;
- **optional dependency:** failure does not block the core outcome;
- **recovery dependency:** only needed during restore, audit, or continuity;
- **migration dependency:** temporary coexistence or reconciliation path.

### Runtime graph

```mermaid
flowchart TD
    C["Business capability"] --> A["Application"]
    A --> I["Integration or job"]
    I --> D["Authoritative data"]
    A --> P["Platform or vendor"]
    A --> O["Owner and obligations"]
    I --> E["Observed evidence"]
```

Use the graph to ask impact questions, not to make an attractive diagram. Examples:

- upstream impact: what must work before this component can serve users?
- downstream impact: what consumes its events, files, data, or decisions?
- correlated failure: which nodes share identity, network, cluster, vendor, or region?
- change impact: which contracts and tests must be validated?
- retirement impact: which consumers, records, credentials, and obligations must be removed or transferred?

## Business and technical fitness

Evaluate at least four separate dimensions.

### Business fitness

- capability criticality and differentiation;
- user adoption and workflow fit;
- customer, patient, employee, or project impact;
- ability to meet current and planned business needs;
- duplicate or overlapping capability;
- switching and process-change cost.

### Technical fitness

- reliability, recoverability, performance, and scalability;
- security and privacy posture;
- supportability and skills;
- testability, deployability, and observability;
- integration and data portability;
- vendor/platform lifecycle;
- architecture alignment and change friction.

### Economic fitness

- license and consumption cost;
- infrastructure and support labor;
- incident and manual-work burden;
- integration and reconciliation cost;
- implementation, migration, and exit cost;
- opportunity cost of constrained delivery.

### Risk and obligation fitness

- data sensitivity and access;
- regulatory, contractual, retention, and audit requirements;
- concentration and key-person exposure;
- unsupported components;
- untested recovery and continuity;
- vendor viability and exit feasibility.

Do not collapse everything into one opaque score. Show dimension scores, evidence confidence, and hard constraints. A cheap, stable system may still be unacceptable if it cannot meet a mandatory retention or access rule.

## Disposition choices

A useful portfolio action set includes:

- **tolerate:** current state is acceptable; monitor and review later;
- **invest:** improve fitness while preserving the system;
- **contain:** limit exposure when near-term replacement is impractical;
- **rehost:** move infrastructure with minimal application change;
- **replatform:** adopt a different managed runtime or foundation;
- **refactor:** change internal design to improve fitness;
- **replace/repurchase:** move the capability to another product;
- **consolidate:** merge overlapping systems or consumers;
- **encapsulate:** isolate legacy semantics behind a stable boundary;
- **retain:** keep because it remains fit or is constrained by dependency;
- **retire:** remove capability or application after evidence-based exit.

The familiar “R” labels are not the decision itself. State the capability outcome, target state, dependency changes, owner, investment, sequencing, and proof of completion.

## Portfolio decision matrix

Combine business fitness and technical fitness:

| Business fitness | Technical fitness | Typical action |
|---|---|---|
| High | High | Tolerate, optimize selectively, protect |
| High | Low | Invest, contain, modernize, or replace |
| Low | High | Consolidate, repurpose, or retire |
| Low | Low | Retire unless an obligation or hidden dependency blocks it |

Then adjust for migration difficulty, dependency centrality, risk, and timing. A low-fitness application can remain temporarily because it is coupled to a regulatory archive or a system replacement already in progress.

## Technical debt governance

Debt should be managed as a portfolio of risk and friction, not a shame list.

### Debt categories

- **code and dependency debt:** unsupported libraries, duplication, weak tests;
- **architecture debt:** tight coupling, shared database ownership, cyclic dependencies;
- **data debt:** inconsistent identifiers, undocumented transformations, poor quality;
- **security/privacy debt:** broad privileges, unmanaged secrets, excessive retention;
- **reliability debt:** untested recovery, fragile batch jobs, missing backpressure;
- **operational debt:** no owner, runbook, telemetry, or support path;
- **delivery debt:** manual deployments, slow environments, brittle pipelines;
- **vendor/contract debt:** deprecated APIs, weak export, end-of-support;
- **semantic debt:** terms and metrics differ across systems;
- **AI debt:** unversioned prompts/models, weak evaluations, opaque training/data use.

### Debt record

For each item record:

- affected capability, assets, and dependencies;
- concrete gap and why it exists;
- current consequence and plausible failure;
- evidence and confidence;
- exposure: users, data, money, safety, and blast radius;
- change friction or delay caused;
- workaround and its recurring cost;
- options: tolerate, contain, remediate, replace, or retire;
- owner, funding path, target milestone, and review trigger;
- acceptance criteria and proof of closure.

Avoid story-point estimates as a universal debt metric. They measure local effort, not business exposure.

## Prioritizing debt

A transparent model can structure discussion:

[
Priority approx (impact 	imes likelihood 	imes exposure) + recurring friction + option loss - remediation cost
]

This is not an objective truth. Use ranges, evidence, and sensitivity. Consider:

- incident and security exposure;
- capability criticality;
- number and importance of dependent consumers;
- time lost per change or release;
- manual reconciliation and support burden;
- deadline from end-of-support, contract, or regulation;
- whether delay makes migration harder;
- whether another planned change creates a safe remediation window.

### Debt interest

Debt “interest” is recurring avoidable cost:

- extra engineering time per change;
- repeated incidents and recovery work;
- manual data repair;
- delayed onboarding;
- inability to adopt a safer runtime;
- duplicate licenses or infrastructure;
- slower experiments and business response.

Measure actual friction where possible. A codebase can look untidy but impose little interest; a clean-looking integration can create major business risk through uncertain writes.

## Dependency centrality and blast radius

Graph metrics can help find candidate hubs, but they are not criticality by themselves.

- high fan-in may indicate a shared platform or source of truth;
- high fan-out may indicate an integration hub or correlated failure point;
- bridge nodes can connect otherwise separate domains;
- cycles can reveal unclear ownership and difficult recovery ordering;
- single-provider concentration can create portfolio-wide exposure.

Validate graph findings with workflow and recovery evidence. Ten low-value consumers do not automatically outweigh one safety-critical dependency.

## Rationalization workflow

### 1. Scope by capability

Choose a bounded domain such as project financials, referral management, identity, or estimating. Enterprise-wide discovery without a decision target becomes endless inventory work.

### 2. Establish ownership and decision rights

Name a business owner, technical owner, domain/data owners, security/privacy participants, finance/procurement, and migration authority.

### 3. Discover and reconcile

Build portfolio records and declared/observed dependency maps. Tag uncertainty and stale evidence.

### 4. Define fitness criteria

Agree on capability outcomes, hard obligations, recovery, access, cost horizon, and target architecture principles before scoring products.

### 5. Segment and decide

Select disposition per capability and application. Capture assumptions, alternatives, tradeoffs, and timing in decision records.

### 6. Sequence by dependency

Retire consumers before providers, create replacement interfaces before switching, preserve identity mappings, migrate data reproducibly, and plan coexistence and reconciliation.

### 7. Execute with proof

Use cohort migration, shadow comparison, access validation, recovery tests, and cost tracking. Do not declare success when traffic merely moves.

### 8. Close the old state

Remove credentials, jobs, network paths, licenses, backups, support contracts, dashboards, and documentation; preserve required records; verify billing stops and consumers no longer call the system.

### 9. Refresh the portfolio

Feed runtime evidence, incidents, changes, costs, and exceptions back into the graph.

## Retirement is a production change

A safe retirement plan includes:

- capability owner confirms the capability is removed or replaced;
- consumers are identified through declared and observed evidence;
- records are migrated, archived, retained, or deleted intentionally;
- legal hold and audit requirements are satisfied;
- users and downstream teams receive dated communication;
- replacement and rollback boundaries are clear;
- scheduled jobs, webhooks, integrations, and exports are disabled;
- service and human credentials are revoked;
- domains, certificates, network rules, secrets, and infrastructure are removed;
- monitoring watches for attempted use;
- contracts, licenses, and cloud costs are closed;
- ownership and portfolio records are updated.

A staged “dark period” can reject or isolate requests while retaining rapid recovery. The duration should reflect workflow seasonality; month-end, annual enrollment, or project closeout dependencies may not appear in a short observation window.

## AI-assisted discovery

AI can accelerate evidence extraction from code, contracts, tickets, runbooks, logs, meeting notes, and diagrams. It can propose aliases, capability mappings, dependency candidates, and debt clusters.

Keep it bounded:

- preserve source links and confidence;
- do not treat inferred dependencies as facts;
- exclude or protect sensitive content;
- require owner validation for consequential decisions;
- test extraction across representative document types;
- prevent generated summaries from replacing contractual or runtime evidence.

AI is useful for finding questions. Telemetry, owners, tests, and controlled changes establish the answers.

## Failure modes

### Inventory without decisions

**Failure:** teams collect hundreds of fields but cannot prioritize an action.

**Control:** scope around a capability, renewal, incident, migration, or investment decision.

### Spreadsheet as source of truth

**Failure:** manually maintained rows drift from deployments and runtime behavior.

**Control:** automate evidence collection, timestamp confidence, and reconcile declared and observed state.

### Cost-only rationalization

**Failure:** a low-license system is retired while hidden integration and business disruption cost dominates.

**Control:** evaluate lifecycle economics, capability value, dependencies, and exit complexity.

### Age equals debt

**Failure:** stable, supported systems are replaced while riskier newer systems remain.

**Control:** assess fitness, exposure, supportability, and change friction separately from age.

### One composite score

**Failure:** a weighted average hides mandatory constraints or low-confidence inputs.

**Control:** apply gates, show dimensions, confidence, and sensitivity.

### Missing manual dependencies

**Failure:** retirement breaks a spreadsheet upload, email approval, or specialist process absent from telemetry.

**Control:** combine workflow observation, interviews, file/job evidence, and seasonal validation.

### Runtime traffic equals business criticality

**Failure:** high-volume telemetry is prioritized over rare but critical close, recovery, or emergency paths.

**Control:** map capabilities, timing, recovery dependencies, and failure consequence.

### Debt backlog graveyard

**Failure:** items are recorded but have no consequence, owner, funding, or review trigger.

**Control:** link debt to exposure and change friction, then choose tolerate, contain, remediate, replace, or retire.

### Big-bang consolidation

**Failure:** overlapping systems are forced into one target before semantic differences and migration paths are understood.

**Control:** decompose capabilities, establish canonical identities, migrate cohorts, and reconcile coexistence.

### Premature retirement

**Failure:** a service is shut down after a short no-traffic period, missing quarterly or project-closeout use.

**Control:** use business-calendar evidence, consumer confirmation, staged blocking, and recovery readiness.

### Zombie retirement

**Failure:** the UI disappears but jobs, credentials, storage, licenses, and sensitive records remain.

**Control:** use a closure checklist and verify technical, financial, contractual, and data removal.

### Map becomes sensitive attack inventory

**Failure:** dependency and credential details are exposed too broadly.

**Control:** classify the repository, separate views, enforce least privilege, audit access, and avoid storing secrets.

## Tradeoffs

- **Completeness versus freshness:** exhaustive manual catalogs become stale; automated evidence may lack business meaning.
- **Central consistency versus domain ownership:** a central model improves comparison; domains know semantics and operating reality.
- **Observed versus declared architecture:** telemetry reflects behavior but misses dormant paths; declarations express intent but may be inaccurate.
- **Fine granularity versus usable decisions:** service-level detail aids incidents; application/capability views aid investment.
- **Standardization versus workflow fit:** consolidation reduces cost and complexity; forced uniformity can damage legitimate domain needs.
- **Immediate remediation versus containment:** fixing root causes is durable; containment may be safer during a broader migration.
- **Debt payoff versus feature investment:** remediation reduces exposure and friction; feature delivery creates near-term value.
- **One platform versus concentration risk:** shared platforms reduce duplication but increase correlated blast radius.
- **Rapid retirement versus reversibility:** speed realizes savings; staged closure exposes hidden consumers safely.
- **Rich dependency maps versus information exposure:** detail improves impact analysis but requires strong access governance.

## Construction example: rationalizing project, financial, and scheduling systems

A contractor uses a project-management platform, accounting ERP, scheduling tool, estimating product, payroll service, document drives, BI dashboards, email, and many spreadsheets. Leadership wants an AI project-intelligence layer for schedule and cost overruns.

### Capability map

The team maps capabilities before products:

- opportunity and estimating;
- project setup and canonical identifiers;
- commitments, change management, and budgets;
- actual cost, invoices, and payment;
- labor, payroll, and prevailing-wage evidence;
- schedule planning and progress;
- document and field evidence;
- forecasting and executive reporting.

The ERP owns posted actuals and payment state. The project platform owns declared project-management records. The scheduling system owns schedule versions and data dates. Spreadsheets may contain real forecasting logic but are not automatically authoritative.

### Observed dependency graph

Discovery finds:

- a nightly ERP export feeding BI;
- a project-cost-code mapping spreadsheet maintained by one employee;
- a scheduling export manually uploaded each week;
- email attachments feeding invoice entry;
- a payroll file joined by employee and project aliases;
- dashboards that query different snapshots of “committed cost”;
- an old server still producing month-end reports;
- an unused-looking license required for project closeout archives.

The mapping spreadsheet is technically simple but has high bridge centrality and key-person risk. It becomes a priority data/operational debt item.

### Portfolio decisions

- preserve authoritative ERP and project systems while strengthening contracts;
- build a governed canonical project/cost-code mapping product;
- replace manual schedule upload with a monitored adapter if justified;
- consolidate redundant dashboards only after metric semantics align;
- encapsulate the old server and migrate its closeout records before retirement;
- prevent the AI layer from becoming another source of financial truth;
- retire unused licenses only after identity, archive, seasonal, and consumer evidence.

### Debt prioritization

The team prioritizes uncertain ERP posting, mapping key-person dependency, broad project access, and untested month-end recovery above cosmetic code cleanup. Each item has owner, exposure, containment, milestone, and closure evidence.

### AI layer

The intelligence service reads governed, versioned snapshots and records source lineage and freshness. It cites schedule version, ERP extract, project state, and metric definitions. AI-generated risk summaries are proposals for review. The service cannot write commitments, costs, schedules, or payroll.

## Healthcare operations variation

A health system rationalizes referral, scheduling, patient communication, document exchange, billing, and analytics applications.

A low-traffic fax/document service may be critical for external referrals. A patient-matching spreadsheet may create safety and privacy risk despite low technical complexity. Quarterly regulatory reporting and emergency downtime workflows will not appear in a short traffic sample.

The electronic health record remains authoritative for patient and clinical facts. Rationalization must preserve retention, legal hold, disclosure evidence, patient matching, clinical continuity, and minimum-necessary access. Retirement requires validated archive retrieval and downtime procedures, not just data export.

AI may summarize inventory and workflow evidence, but it cannot decide that a clinical dependency is safe to remove. Owners must validate capability consequences and perform controlled tests.

## Interview prompt

> A mid-sized contractor has an ERP, project-management platform, scheduling tool, estimating system, payroll service, document drives, BI dashboards, an old reporting server, and hundreds of spreadsheets. Leadership wants to reduce cost and launch an AI system for project cost and schedule risk. Design application portfolio rationalization, dependency mapping, technical-debt prioritization, and safe retirement. Explain how you avoid creating another source of truth.

## Worked answer

### 1. Scope by capabilities and decisions

I would scope the first pass to project financial and schedule visibility because it supports a concrete modernization and AI decision. I would identify capability owners, system owners, data/security participants, finance/procurement, and long-term service ownership.

### 2. Establish authoritative boundaries

I would declare candidate sources of truth: ERP for posted actuals and payment, project platform for governed project records, scheduling tool for versioned schedules, identity provider for users. I would validate these with business owners because actual practice may differ.

### 3. Discover portfolio and dependencies

I would combine owner interviews and workflow observation with sign-ins, contracts, cloud and server inventory, repositories, pipelines, scheduled jobs, API/webhook/file-transfer evidence, query history, reports, incidents, and support tickets. Every node and edge gets source, timestamp, confidence, owner, data class, and failure consequence.

### 4. Evaluate fitness separately

For each application I would score business, technical, economic, and risk/obligation fitness without hiding gates in one average. I would include user adoption, workflow fit, supportability, recovery, access, integration, lifecycle cost, migration difficulty, vendor support, and exit.

### 5. Register and prioritize debt

I would record concrete consequences: the mapping spreadsheet creates key-person and semantic risk; the old server has unsupported dependencies and closeout obligations; uncertain ERP writes can duplicate financial effects; broad dashboard access exposes projects; manual schedule uploads create stale analysis.

Priority reflects capability impact, likelihood, exposure, recurring friction, option loss, remediation cost, and upcoming deadlines.

### 6. Choose dispositions

I would tolerate fit systems, invest in authoritative contracts and identity mappings, contain the old server, consolidate dashboards after metric alignment, automate the schedule integration if value supports it, and retire software only after consumers and records move.

### 7. Build the AI system as a consumer

The AI layer consumes governed snapshots through adapters. It records lineage, version, freshness, prompt/model, and citations. It produces reviewable risk proposals, not financial or schedule truth. It receives project-scoped authorization and has no write permission to systems of record in the initial phase.

### 8. Sequence and verify retirement

I would migrate consumers before providers, preserve record relationships and retention, test archive retrieval and recovery, revoke identities, stop jobs and traffic, monitor attempted use through an appropriate business cycle, remove infrastructure and licenses, and confirm cost cessation.

### 9. Keep the graph alive

Deployment, identity, integration, telemetry, finance, and incident evidence continuously refresh the portfolio. Owners periodically validate business meaning. Changes to authoritative systems, critical dependencies, or lifecycle state trigger review.

**One-line conclusion:** rationalize the portfolio by capability value and dependency exposure, govern debt by measurable risk and change friction, and retire systems only when technical, business, data, and contractual evidence all prove the dependency is gone.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST SP 800-160 Vol. 1 Rev. 1 — Engineering Trustworthy Secure Systems](https://csrc.nist.gov/pubs/sp/800/160/v1/r1/final)
- [NIST SP 800-53 Rev. 5 — Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [CISA — Secure by Design](https://www.cisa.gov/securebydesign)
- [CISA — Software Bill of Materials](https://www.cisa.gov/sbom)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [FinOps Framework](https://www.finops.org/framework/)
- [Martin Fowler — Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html)
- [AWS Prescriptive Guidance — Assess, mobilize, and migrate](https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-process/)
