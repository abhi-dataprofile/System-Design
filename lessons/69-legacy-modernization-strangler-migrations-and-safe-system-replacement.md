# Legacy modernization, strangler migrations, and safe system replacement

Legacy systems are rarely just old code. They contain undocumented business rules, historical data, integrations, permissions, operational workarounds, reports, and trusted human routines. Replacing them in one release converts every unknown into cutover risk.

A safer modernization creates seams around the legacy system, moves one business capability at a time, proves equivalent or intentionally improved outcomes, transfers data and authority explicitly, and retires old behavior only after dependencies and recovery obligations are resolved.

## Mental model: move capability and authority through controlled seams

Treat modernization as a sequence of reversible ownership transfers:

```text
discover actual behavior and dependencies
  -> place routing, data, and contract seams
  -> build one bounded replacement capability
  -> shadow, compare, and reconcile
  -> migrate a cohort and its authority
  -> observe outcomes and repair gaps
  -> expand or roll back
  -> archive evidence and decommission legacy paths
```

For each capability ask:

- Which system is authoritative now?
- Which users and records are in the migrated cohort?
- Where are reads served?
- Where are writes accepted?
- How are old and new identities mapped?
- How are side effects deduplicated?
- What does rollback restore?
- When may the legacy path stop?
- What evidence must remain after retirement?

The goal is not merely new technology. It is a safe transfer of business responsibility.

## When to modernize

Modernization may be justified by:

- unsupported runtime or database;
- security or compliance exposure;
- inability to change critical workflows;
- recurring outages or manual reconciliation;
- poor integration boundaries;
- scaling or performance limits;
- unavailable skills;
- high license or operating cost;
- blocked product or AI capabilities;
- vendor end-of-life;
- inconsistent data and reporting.

Do not modernize only because the stack is unfashionable. A stable system with bounded cost and risk may deserve encapsulation, not replacement.

Compare options:

| Option | Use when |
|---|---|
| Leave and monitor | Risk and change demand are low |
| Rehost | Infrastructure is the main problem |
| Replatform | Managed runtime/database removes meaningful toil |
| Refactor | Architecture blocks important changes |
| Encapsulate | Core is stable but interfaces are poor |
| Replace with SaaS | Capability is commodity and vendor fit is strong |
| Rebuild | Business differentiation and control justify cost |
| Retire | Capability no longer provides value |

## Start with an evidence-backed inventory

Build a portfolio map:

- applications and versions;
- modules and business capabilities;
- users, roles, and critical workflows;
- data stores, schemas, volumes, and retention;
- APIs, files, queues, reports, macros, and scheduled jobs;
- upstream and downstream consumers;
- identities and access;
- infrastructure and runtime;
- SLOs, incidents, and recovery;
- costs and contracts;
- compliance and audit obligations;
- known workarounds;
- source-code and test coverage;
- owners and operational knowledge.

Use logs, database access, network flows, job schedules, code search, interviews, and process mining. Documentation alone often misses spreadsheets, file drops, personal scripts, and reports.

Classify dependencies as active, uncertain, or obsolete. Do not decommission an “unused” interface until usage evidence and owner sign-off support that conclusion.

## Define modernization outcomes

Set measurable outcomes such as:

- fewer reconciliation defects;
- reduced time to change;
- lower outage or recovery risk;
- improved workflow cycle time;
- supported security posture;
- trusted data ownership;
- lower operational cost;
- better user adoption;
- ability to add bounded AI assistance.

Include guardrails:

- no lost or duplicated financial records;
- preserved authorization;
- no broken statutory reports;
- acceptable performance;
- recovery within target;
- full lineage for migrated data;
- manual continuity during cutover.

A new system can be technically successful and operationally worse. Measure user and business outcomes.

## Find seams

A seam is a controlled boundary where behavior can be intercepted or replaced.

Common seams:

- reverse proxy or API gateway;
- UI navigation;
- façade API;
- event stream;
- file adapter;
- database view;
- change-data capture;
- identity broker;
- workflow router;
- batch scheduler;
- report/data product;
- domain-specific anti-corruption layer.

Choose seams around bounded capabilities, not arbitrary code layers.

For example, route “new invoice intake” to a replacement service while historical invoice inquiry remains in the legacy system. Avoid splitting one invariant across both systems without an explicit coordination design.

## Strangler pattern

A strangler migration places a façade in front of old and new implementations.

```text
clients -> stable façade/router
              -> legacy capability
              -> replacement capability
```

Routing may use:

- endpoint or operation;
- tenant/customer;
- project/facility;
- user group;
- record creation date;
- region;
- workflow type;
- feature flag.

The façade should not become a permanent distributed monolith. Keep policy explicit, observable, and removable.

Do not assume all calls can be routed independently. A workflow may require sticky routing so one case remains on one implementation.

## Anti-corruption layer

Legacy models often encode concepts differently from the target domain.

An anti-corruption layer:

- translates identities, fields, units, and statuses;
- isolates legacy quirks;
- preserves version and source lineage;
- validates invariants;
- converts errors;
- prevents new code from depending on legacy internals.

Example: the legacy status `C` may mean “closed for entry,” not “financially complete.” Translate to a qualified concept rather than reuse a misleading generic status.

Keep translations versioned and tested. An anti-corruption layer is not permission to invent canonical truth.

## Source of truth and write ownership

At every phase publish an authority matrix:

| Entity/capability | Legacy reads | New reads | Legacy writes | New writes | Authority |
|---|---:|---:|---:|---:|---|
| Historical invoices | Yes | Shadow | Yes | No | Legacy |
| New invoice intake cohort | Mirror | Yes | No | Yes | New |
| Project identity | Yes | Yes | Controlled | Controlled | Identity service |
| Reporting snapshot | Yes | Yes | N/A | N/A | Versioned product |

Prefer one authoritative writer per invariant.

Dual writing from application code is dangerous:

1. write to legacy succeeds;
2. write to new fails or times out;
3. systems diverge;
4. retry may duplicate one side.

Alternatives include:

- authoritative write plus transactional outbox;
- CDC replication;
- workflow with durable intent and reconciliation;
- staged migration by cohort;
- adapter that writes one authority and projects to the other.

If dual write is unavoidable, persist an operation ledger, use idempotency, expose partial state, and reconcile continuously. Do not claim atomicity across unsupported systems.

## Data migration

A migration pipeline should:

1. extract from an immutable source snapshot;
2. preserve raw values and source keys;
3. transform through versioned mappings;
4. validate schema and business invariants;
5. load idempotently;
6. reconcile counts, control totals, relationships, and samples;
7. capture errors in quarantine;
8. apply CDC or incremental catch-up;
9. record a signed manifest;
10. repeat in rehearsal.

Reconcile more than row counts:

- monetary totals;
- statuses by cohort;
- parent-child relationships;
- unique and orphan keys;
- temporal history;
- attachments and checksums;
- permissions;
- open workflow state;
- retention and legal holds;
- deletions and consent.

A migrated row is not valid merely because the load succeeded.

## Identity mapping

Legacy and replacement systems may use different IDs.

Create a mapping registry with:

- tenant scope;
- legacy type and ID;
- target type and ID;
- mapping method;
- confidence;
- source evidence;
- effective dates;
- review status;
- merge/split history.

Do not use fuzzy names for automatic financial or clinical mapping. Quarantine ambiguous vendors, projects, contracts, or patients.

Preserve legacy IDs as searchable aliases for support and audit, but do not let them bypass tenant authorization.

## Historical, open, and new records

Choose record treatment deliberately:

- **historical read-only:** remain in legacy or archive;
- **migrate history:** load complete history to new system;
- **open-record migration:** transfer active cases with state and ownership;
- **new-only:** new records use replacement; old records finish in legacy;
- **hybrid:** summary history plus source archive.

Open workflows are hardest. Migrate:

- state;
- current owner;
- timers and deadlines;
- approvals and evidence versions;
- external operation IDs;
- retry/outcome-unknown state;
- audit history;
- policy/workflow version.

Never restart an in-flight business process as if it were new without considering duplicate side effects.

## Shadow reads and comparison

Before serving users from the new path:

1. send equivalent read requests or source snapshots to both systems;
2. normalize expected semantic differences;
3. compare structured outputs;
4. classify differences;
5. sample for domain review;
6. track by cohort and rule.

Difference classes:

- expected intentional change;
- legacy defect corrected;
- target defect;
- mapping/data defect;
- timing/consistency difference;
- authorization mismatch;
- unknown.

Do not require byte-for-byte equality if the legacy behavior is wrong. Create an approved equivalence contract.

For AI outputs, compare evidence, policy, and task outcomes rather than exact prose.

## Shadow writes and dark launch

A shadow write lets the new system process an intent without owning the external effect.

Options:

- persist candidate state in an isolated target;
- run validation and workflow with tools disabled;
- write to a sandbox;
- generate a diff or proposal;
- consume mirrored events without publishing downstream commands.

Never let shadow mode send real emails, ERP writes, dispatch changes, or clinical messages. Use separate credentials and egress controls.

Shadow traffic must still respect data policy and cost.

## Cohort migration

Move bounded cohorts:

- internal users;
- one tenant/customer;
- one project/facility;
- one region;
- one workflow type;
- low-risk new records;
- read-only users before writers.

Define entry, exit, and rollback criteria. Use sticky routing so records do not alternate systems.

Monitor:

- adoption;
- errors;
- cycle time;
- reconciliation differences;
- support load;
- authorization;
- data freshness;
- duplicate effects;
- outcome quality;
- cost.

Expand only after the cohort is stable through representative business cycles such as month-end, payroll, project close, or seasonal load.

## Cutover

A cutover plan includes:

- decision owner;
- exact scope;
- readiness evidence;
- source freeze or bounded write window;
- final snapshot/CDC position;
- mapping and reconciliation results;
- routing/configuration change;
- cache and session handling;
- credential rotation;
- communications;
- support staffing;
- manual continuity;
- rollback triggers;
- post-cutover verification;
- legacy write fencing.

Use rehearsals with production-scale, sanitized or approved data. Measure duration and unknowns.

A successful cutover means business correctness and recoverability, not only green infrastructure.

## Rollback is not always symmetric

After new writes begin, simply routing back may lose target-only changes or duplicate actions.

Define rollback modes:

- traffic rollback before writes;
- application rollback with compatible data;
- forward fix;
- temporary read-only mode;
- dual-read with one writer;
- reverse synchronization;
- manual reconciliation;
- disaster recovery.

Record a point of no return. After an irreversible schema, contract, or business-effect transition, forward recovery may be safer than rollback.

## Reporting and analytics during migration

Old and new systems may coexist for months.

Create a migration-aware data product with:

- source system;
- authority period;
- semantic version;
- cohort;
- duplicate resolution;
- restatement policy;
- completeness status;
- reconciliation.

Avoid summing both copies. Deduplicate by business identity and authority interval.

Label dashboards and AI answers with latest complete period and migration limitations. A mixed-source trend may need a break marker.

## AI modernization

AI can help:

- analyze code and dependencies;
- map fields and statuses;
- classify unknown integrations;
- generate test candidates;
- summarize reconciliation differences;
- draft migration documentation;
- identify duplicate business rules.

Controls:

- do not expose sensitive legacy data to unapproved models;
- verify generated mappings with deterministic rules and domain review;
- sandbox generated migration code;
- require lineage for transformed data;
- prohibit direct production execution;
- evaluate on rare and historical cases;
- preserve source evidence.

Do not use an LLM to infer financial or clinical meaning from column names alone.

## Security and access migration

Migrate:

- users and workload identities;
- roles and group mappings;
- tenant/project/facility scope;
- separation of duties;
- support and break-glass paths;
- audit;
- secrets and certificates;
- service-to-service trust;
- data classifications.

Test authorization differentials between systems. A functionally correct new screen that broadens access is a failed migration.

Retire legacy credentials and network paths after traffic moves. Dormant access is part of the attack surface.

## Decommissioning

Retirement requires evidence:

- no production traffic;
- no scheduled jobs;
- no active users;
- no downstream consumers;
- completed or transferred workflows;
- reconciled data;
- required archive and search access;
- retention and legal hold preserved;
- restore/read capability tested;
- credentials revoked;
- DNS/routes removed;
- infrastructure and licenses terminated;
- ownership transferred;
- runbooks updated.

Use an observation window after write shutdown. Monitor denied or unexpected access attempts.

An archive should preserve meaning, metadata, permissions, and retrieval procedures—not just database files no one can interpret.

## Failure modes

| Failure mode | Defense |
|---|---|
| Big-bang replacement | Capability seams and cohort migration |
| Inventory misses spreadsheet/file consumer | Runtime evidence and owner attestation |
| Façade becomes permanent monolith | Explicit removal milestones and bounded routing |
| Dual write diverges silently | One writer, outbox/CDC, operation ledger, reconciliation |
| Read comparison flags intentional improvement | Approved semantic equivalence contract |
| New system alternates with old per request | Sticky cohort/record routing |
| Row counts match but money differs | Control totals and business-invariant reconciliation |
| Fuzzy identity maps wrong vendor/project | Mapping registry and ambiguous quarantine |
| Open workflow restarts and repeats effect | Migrate state, approvals, operation IDs, and history |
| Shadow mode sends real action | Isolated credentials and blocked egress |
| Rollback ignores target-only writes | Explicit rollback mode and authority ledger |
| Mixed-source report double counts | Authority intervals and business-key deduplication |
| Legacy permissions broaden in replacement | Differential authorization tests |
| AI-generated mapping invents semantics | Domain review and deterministic validation |
| “Unused” system still runs month-end job | Full business-cycle observation |
| Database is deleted before legal archive | Retention, hold, retrieval, and restore evidence |
| Legacy credentials remain active | Decommission checklist and access monitoring |
| Modern stack preserves broken workflow | Outcome-based redesign, not code translation |

## Tradeoffs

| Choice | Benefit | Cost or risk |
|---|---|---|
| Big bang | Short coexistence | Highest cutover and rollback risk |
| Strangler | Incremental evidence | Longer temporary complexity |
| Rehost | Fast infrastructure exit | Preserves architecture limits |
| Refactor | Better maintainability | Cost and regression risk |
| SaaS replacement | Faster commodity capability | Fit gaps and vendor dependence |
| One authoritative writer | Clear invariants | Requires careful routing |
| Dual write | Faster coexistence | Divergence and duplicate risk |
| Migrate all history | Unified experience | Time, cost, and mapping complexity |
| Archive history | Simpler target | Split user experience |
| New-record-only migration | Low state-transfer risk | Long coexistence |
| Open-record migration | Faster legacy retirement | Highest workflow complexity |
| Shadow comparison | Realistic evidence | Cost and privacy concerns |
| Strict equivalence | Easy gate | Preserves legacy defects |
| Intentional redesign | Better outcome | Harder comparison and change management |

## Construction example: replacing a legacy project-cost and invoice system

A contractor has a legacy database and desktop workflow for project budgets, commitments, change orders, invoice approvals, and month-end reports. Project teams also use a modern project-management system, while accounting posts into an ERP. Several spreadsheets and scheduled exports depend on legacy IDs.

The company first maps capabilities and consumers. It discovers that one “inactive” export feeds a monthly prevailing-wage report and that project status `C` has a different meaning in accounting and operations.

A façade provides a stable project-financial API. An anti-corruption layer translates qualified statuses, cost codes, IDs, accounting periods, and units without exposing legacy tables.

Migration proceeds:

1. new project read APIs shadow legacy results;
2. project identity mappings are reviewed;
3. new projects use the replacement budget service;
4. historical projects remain legacy-owned;
5. invoice intake for one project cohort moves to the new workflow;
6. approved effects post to the ERP with stable operation IDs;
7. CDC projects legacy corrections into the migration store;
8. a versioned financial product combines sources using authority intervals.

One invoice post times out after the ERP may have accepted it. The workflow enters outcome-unknown, looks up the stable operation ID, and records the ERP result before proceeding. Routing back to legacy would not be a safe rollback after this point.

Month-end rehearsals reconcile budget, commitments, approved changes, invoiced amount, retainage, and ERP balances—not just records. Users compare reports and explain every material difference.

Legacy writes are eventually fenced. The team observes a full month-end cycle, archives historical evidence with permissions and retrieval tooling, removes file consumers, revokes service accounts, and then terminates the database and licenses.

## Healthcare operations variation

A healthcare organization may replace a scheduling, authorization, or operational coordination system while clinical systems remain authoritative.

Use verified patient/encounter identity, strict PHI controls, clinical and operational role boundaries, downtime procedures, complete audit, and regulatory retention. Open appointments, authorizations, and tasks need explicit state migration.

Shadow systems must not send patient messages or create clinical orders. Cutover requires clinical and operational validation, identity reconciliation, manual continuity, and tested archive access.

## Interview prompt

**Design a safe migration from a legacy construction project-cost and invoice system to a modern service integrated with project management and ERP. The legacy system has undocumented rules, spreadsheets, month-end jobs, historical IDs, open approvals, and downstream reports. Writes cannot be duplicated, reporting must remain correct during coexistence, and rollback may be unsafe after ERP effects. Adapt the design to healthcare operations.**

## Worked answer

1. **Define outcomes and guardrails.** State why modernization matters, what must improve, and which financial, security, workflow, and recovery invariants cannot break.
2. **Inventory reality.** Map capabilities, users, data, jobs, files, reports, identities, integrations, access, workarounds, incidents, cost, and owners using runtime evidence.
3. **Choose capability seams.** Add a façade/router and anti-corruption layer around bounded workflows rather than rewriting arbitrary code layers.
4. **Publish authority.** For every entity and cohort, define read path, write path, source of truth, routing stickiness, and rollback mode.
5. **Avoid unsafe dual writes.** Prefer one writer plus outbox, CDC, or durable workflow; if unavoidable, use an operation ledger and continuous reconciliation.
6. **Migrate data reproducibly.** Snapshot, version mappings, load idempotently, quarantine ambiguity, catch up changes, and reconcile business totals and relationships.
7. **Handle open work.** Preserve state, owner, deadlines, approvals, evidence, operation IDs, retries, and audit so effects do not repeat.
8. **Prove behavior.** Run shadow reads/writes, semantic diffs, authorization tests, sandbox integrations, and domain review; classify intentional differences.
9. **Migrate cohorts.** Start with bounded users/projects/new records, observe representative cycles, expand by evidence, and keep manual continuity.
10. **Cut over deliberately.** Rehearse final sync, routing, fencing, credential changes, communications, verification, and forward/rollback decisions.
11. **Operate mixed reporting.** Use source/authority intervals, semantic versions, deduplication, completeness markers, and restatement policy.
12. **Retire with evidence.** Observe no usage through full cycles, archive meaning and access, preserve holds, revoke credentials, remove routes, and terminate cost.
13. **Adapt to healthcare.** Add verified encounter identity, PHI policy, clinical authority, downtime, patient communication controls, audit, and retention.

**One-line conclusion:** Safe modernization transfers one bounded capability and its authority at a time, proving data, behavior, access, and external effects before the legacy path is fenced and retired.

## References

- [Martin Fowler — Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html)
- [Microsoft Azure Architecture Center — Anti-Corruption Layer pattern](https://learn.microsoft.com/azure/architecture/patterns/anti-corruption-layer)
- [AWS Prescriptive Guidance — Strangler Fig pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/strangler-fig.html)
- [Martin Fowler — Parallel Change](https://martinfowler.com/bliki/ParallelChange.html)
- [Debezium documentation](https://debezium.io/documentation/)
- [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)
- [HL7 FHIR Workflow module](https://hl7.org/fhir/workflow.html)
