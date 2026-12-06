# Production readiness reviews, service ownership, and operational handoff

A prototype proves that a path can work. Production readiness proves that an organization can depend on the capability, detect when it is wrong, recover when it fails, and improve it after the original builders leave.

This is especially important for Forward Deployed Engineers. FDE work often begins with urgency, incomplete requirements, direct customer access, broad experimentation, and a small team that understands the whole system. Those conditions are useful for discovery but dangerous as a permanent operating model. A successful handoff transfers not only code, but also authority, context, evidence, operational skill, and an explicit backlog of remaining risk.

## Mental model: launch is a transfer of dependency and accountability

Treat production launch as a controlled transfer:

- **users** begin depending on the capability;
- **business processes** assume its outputs or actions are available;
- **data and system owners** accept new flows and semantics;
- **operators** accept detection, response, recovery, and change responsibility;
- **the organization** accepts residual risk and ongoing cost.

A production-readiness review (PRR) is the evidence-based decision that this transfer is safe for a declared scope. It is not a generic checklist meeting and it is not proof that the system can never fail.

Readiness has four states:

1. **Not applicable:** the control does not apply, with a reason.
2. **Ready:** evidence demonstrates the requirement.
3. **Conditionally ready:** bounded residual risk has an owner, compensating control, expiry, and remediation plan.
4. **Not ready:** the gap can cause unacceptable impact for the proposed scope.

The same system can be ready for an internal read-only pilot and not ready for autonomous financial writes or patient-care decisions.

**Core rule:** readiness is always readiness for a specific capability, cohort, traffic level, action authority, and failure consequence.

## When to use a production-readiness review

Use a formal PRR before:

- the first production launch;
- material traffic, user, region, or tenant expansion;
- a new class of sensitive data;
- changing from read-only to write or action authority;
- introducing a new model, provider, integration, or system of record;
- changing availability or recovery commitments;
- handing operation to another team;
- removing a manual control, fallback, or legacy path;
- migrating critical state or retiring a dependency;
- moving from assisted to partially or fully automated decisions.

Use a lighter delta review for routine changes inside an already proven envelope. Repeating the entire launch process for every release creates bureaucracy and hides the decisions that actually change risk.

## Define the production capability

Before reviewing components, define the user-visible capability:

- who uses it and for what decision or action;
- business hours, locations, tenants, and cohorts;
- authoritative inputs and outputs;
- allowed and prohibited actions;
- acceptable delay, staleness, error, and unavailability;
- human fallback or degraded mode;
- security, privacy, contractual, and retention obligations;
- upstream, downstream, identity, vendor, and manual dependencies;
- support channels and escalation;
- exit, rollback, or containment boundary.

Review the end-to-end capability rather than declaring each component individually healthy. An API can meet its latency target while stale source data makes the user decision wrong.

## Service ownership

A service needs one accountable operating owner, but ownership is multidimensional.

| Responsibility | Accountable party | Examples |
|---|---|---|
| Business outcome | Business/capability owner | Value, workflow, acceptable risk |
| Service operation | Service owner/team | SLOs, incidents, changes, recovery |
| Domain semantics | Domain/data owner | Source of truth, definitions, quality |
| Security and privacy | Control owners and service team | Access, threats, evidence, remediation |
| Vendor relationship | Vendor/service manager | Contract, escalation, renewal, exit |
| AI behavior | Product/model owner | Evaluation, limits, change policy |
| Financial ownership | Budget owner | Unit economics, capacity, licenses |
| User support | Support owner | Intake, triage, communications |

Avoid split accountability such as “IT owns the infrastructure, the vendor owns the application, and finance owns the data” with nobody owning the user-facing outcome.

### Ownership test

Ask:

- Who receives the first alert?
- Who can stop or degrade the service?
- Who decides whether an output is correct?
- Who communicates to users?
- Who can approve emergency access?
- Who restores state and validates business recovery?
- Who funds remediation and ongoing operation?
- Who approves retirement?

If the answers are names from the temporary project team, handoff is incomplete.

## Readiness dimensions

### 1. Product and workflow readiness

Evidence should show:

- user problem and success measures are clear;
- target cohort and exclusions are explicit;
- workflows include normal, exception, cancellation, correction, and dispute paths;
- accessibility and usability have been tested with representative users;
- training, communications, support, and feedback channels exist;
- manual work and shadow spreadsheets are understood;
- launch does not silently remove a necessary control;
- adoption and business outcome can be measured.

### 2. Architecture and dependency readiness

Confirm:

- system context and data-flow diagrams match deployed reality;
- authoritative sources and field ownership are declared;
- APIs, events, files, jobs, manual steps, identity, and vendors are mapped;
- contracts are versioned and compatibility is tested;
- cyclic and correlated dependencies are understood;
- failure propagation and degraded behavior are designed;
- external side effects are idempotent or reconcilable;
- quotas, rate limits, timeouts, retries, backpressure, and queues are bounded;
- vendor deprecation and outage behavior are known.

### 3. Data readiness

Confirm:

- data purpose, classification, residency, retention, and deletion are documented;
- lineage identifies source version and transformation;
- quality checks cover completeness, validity, consistency, timeliness, and uniqueness where relevant;
- canonical identities and mapping ownership are defined;
- backfills, replay, corrections, and late data are safe;
- schema changes are versioned and observable;
- production, test, and evaluation data are separated and authorized;
- reconciliation proves that important records did not disappear or duplicate;
- backups and archives can be restored into usable state.

### 4. Security and privacy readiness

Evidence includes:

- threat model and abuse cases;
- federated human identity and narrow workload identity;
- least-privilege roles and effective-access tests;
- secrets, keys, rotation, and emergency access;
- encryption and network boundaries;
- dependency and artifact provenance;
- input validation and output encoding;
- audit events, tamper resistance, and retention;
- incident notification and forensic access;
- privacy purpose, minimization, consent or authorization, deletion, and subject/patient/customer rights where applicable;
- vendor and subprocessor review;
- penetration or adversarial testing proportional to risk.

### 5. Reliability and capacity readiness

Define service-level indicators (SLIs) from the user outcome, then set service-level objectives (SLOs) and error-budget policy.

Evidence should cover:

- expected and peak demand;
- load, stress, soak, and dependency-limit tests;
- saturation signals and safe autoscaling limits;
- queue growth and recovery time;
- single points and correlated failure;
- failure injection and degraded operation;
- retry storms and thundering herds;
- capacity headroom and procurement lead time;
- recovery point and recovery time objectives;
- restore and failover tests with business validation.

Availability percentage alone is insufficient. Freshness, completeness, correctness, and successful business effect may be better indicators.

### 6. Observability readiness

Operators need to answer:

- Is the user-facing capability working?
- Is data current and complete?
- Are external actions succeeding exactly once from the business perspective?
- Is access appropriate?
- Is AI behavior inside its accepted envelope?
- Where is the bottleneck or failure?
- Which cohorts, projects, patients, or transactions are affected?

Use metrics, logs, traces, audit events, data-quality results, reconciliation, and synthetic journeys. Dashboards must connect symptoms to actions. Alerts should be actionable, owned, deduplicated, and tested.

### 7. Operations and incident readiness

Require:

- service catalog entry and ownership;
- severity model and escalation contacts;
- runbooks for likely and high-impact scenarios;
- alert routing and on-call or business-hours coverage aligned to commitments;
- incident command, communication, and status-update process;
- safe stop, feature flags, traffic controls, and kill switches;
- vendor escalation and support entitlement;
- evidence preservation and timeline reconstruction;
- post-incident learning and follow-up ownership;
- game days that test people and process, not just automation.

### 8. Change and release readiness

Confirm:

- source, configuration, prompts, policies, schemas, and infrastructure are versioned;
- build and deployment are repeatable;
- artifacts are traceable and promoted rather than rebuilt inconsistently;
- tests cover unit, contract, integration, workflow, security, performance, data, and AI behavior;
- canary, cohort, or progressive delivery exists where useful;
- database and contract changes are backward compatible;
- rollback limits are known;
- forward recovery exists when rollback would corrupt or strand state;
- change ownership and approval match risk.

### 9. Cost and sustainability readiness

Define:

- fixed and variable cost drivers;
- unit economics per transaction, document, project, user, patient, or model call;
- budgets, quotas, forecasts, and anomaly alerts;
- license utilization and vendor overages;
- storage/retention growth;
- operational labor and support burden;
- cost behavior during retries, reprocessing, or attack;
- owner for optimization and commercial decisions.

A technically successful pilot can be unfit for production if its cost grows faster than value.

### 10. AI readiness

For AI-assisted or agentic systems, add:

- task and prohibited-use definition;
- versioned model, prompt, tools, retrieval sources, and policies;
- frozen evaluation sets with representative cohorts and difficult cases;
- quality, groundedness, refusal/abstention, safety, and calibration measures appropriate to the task;
- human review and override;
- prompt-injection, tool-abuse, and data-exfiltration tests;
- permissions and transaction limits separate from model capability;
- provenance and replay for consequential outputs;
- model/provider change detection and regression gates;
- fallback when AI is unavailable or uncertain;
- monitoring for input, retrieval, outcome, and operational drift;
- incident classification and kill switch.

Model quality is only one readiness dimension. The surrounding system must constrain, verify, and observe consequences.

## Evidence, not attestations

A checkbox saying “backup configured” is weak evidence. Stronger evidence is a dated restore exercise showing recovered state, elapsed time, validation results, gaps, and owner.

Examples:

| Claim | Useful evidence |
|---|---|
| Access is project-scoped | Effective-permission tests across representative roles and projects |
| Retries do not duplicate invoices | Failure test showing stable operation ID and reconciliation |
| Alerts work | Alert fired in a game day, routed to the owner, and led to the runbook |
| Recovery meets the objective | Timed restore/failover with business record validation |
| AI cites sources correctly | Frozen cohort evaluation plus sampled workflow review |
| Data can be deleted | Executed deletion test covering primary, derived, cache, and vendor copies |
| Vendor exit is possible | Export restored into an independent usable representation |
| Team owns the service | Receiving operators execute scenarios without the builders driving |

Every readiness item should link to evidence, owner, date, environment, and validity period.

## Risk-tiered launch gates

Not every gap blocks every launch.

### Hard blockers

Common blockers include:

- no accountable owner;
- unknown or unauthorized sensitive-data use;
- uncontrolled production credentials;
- no way to stop consequential actions;
- unacceptable risk of duplicate financial, contractual, or clinical effects;
- no recovery for critical durable state;
- missing required legal, security, privacy, or contractual approval;
- no support path for the promised operating period.

### Conditional acceptance

A gap may be accepted when:

- scope and exposure are bounded;
- compensating controls reduce the specific risk;
- monitoring detects worsening conditions;
- business and technical owners accept residual risk;
- remediation has funding, milestones, and expiry;
- launch can be contained or reversed.

### Non-blocking backlog

Cosmetic improvements and low-impact optimizations may follow launch. Record them with ownership so “non-blocking” does not mean forgotten.

## Go, conditional go, or no-go

The decision record should state:

- reviewed capability and launch scope;
- date, participants, owners, and evidence;
- ready, conditional, not-ready, and not-applicable items;
- accepted risks and compensating controls;
- traffic/cohort/action limits;
- launch sequence and observation windows;
- stop conditions and decision authority;
- rollback, forward-recovery, or containment plan;
- stabilization period;
- next review triggers.

The meeting should resolve disputed risk, not read the checklist aloud.

## Progressive launch

A safe progression may be:

1. internal development with synthetic data;
2. authorized shadow mode with no user-visible effect;
3. read-only pilot for a bounded cohort;
4. recommendations with human approval;
5. limited actions with strict policy and transaction caps;
6. broader cohort expansion;
7. higher autonomy only after outcome evidence.

Do not equate more automation with maturity. A durable human approval can be the correct production design.

## Operational handoff

Handoff is a process, not a document drop.

### Phase 1: involve the receiving team early

Receiving operators join design decisions, failure tests, SLO definition, and runbook creation. They should influence operability before architecture is fixed.

### Phase 2: co-own

Builders and receiving team share changes, incidents, support, releases, and reviews. Knowledge becomes exercised behavior.

### Phase 3: shadow

The receiving team observes the builders operate real scenarios and explains back the decision logic.

### Phase 4: reverse-shadow

The receiving team leads deployment, alert response, incident simulation, restore, access change, and user support while builders observe.

### Phase 5: transfer authority

Change, operational, access, vendor-escalation, budget, and stop authority move to named owners. Credentials and administrative groups reflect the new ownership.

### Phase 6: stabilize

The builders remain available through a defined warranty/stabilization period with response expectations. Trends, unresolved gaps, and support volume are reviewed.

### Phase 7: exit

Temporary access is revoked, project-specific infrastructure and channels are removed or transferred, ADRs and service catalog are current, and remaining backlog has funded owners.

## Handoff package

A durable package includes:

- capability statement, scope, users, and prohibited uses;
- architecture, trust boundaries, dependencies, and data flows;
- sources of truth and canonical identity mappings;
- repositories, environments, pipelines, artifacts, and configuration;
- ownership and escalation matrix;
- SLOs, dashboards, alerts, and error-budget policy;
- runbooks and known failure modes;
- recovery, reconciliation, and continuity procedures;
- access model, service identities, secrets ownership, and break-glass process;
- data dictionary, lineage, retention, deletion, and quality controls;
- AI evaluation suites, model/prompt/tool versions, thresholds, and change policy;
- vendor contracts, support, quotas, limits, and escalation;
- cost model, budgets, licenses, and capacity assumptions;
- ADRs, exceptions, accepted risks, and technical-debt backlog;
- release, rollback, forward-recovery, and kill-switch procedures;
- training, user support, feedback, and product roadmap;
- proof that operators completed reverse-shadow exercises.

Documentation should be generated or validated from live systems where possible. Stale handoff documents can be more dangerous than admitted unknowns.

## Production readiness as continuous control

A PRR snapshot decays. Trigger reassessment when:

- traffic or user cohort grows materially;
- a new region, tenant, or data class is added;
- a system changes from read to write;
- recovery or availability promises change;
- model, provider, tool, retrieval source, or agent permission changes;
- an incident invalidates an assumption;
- vendor terms, quotas, APIs, or support change;
- ownership or on-call model changes;
- a conditional risk reaches expiry.

Continuously collect conformance evidence from deployments, identities, tests, telemetry, cost, data quality, exceptions, and recovery exercises.

## Failure modes

### Checklist theater

**Failure:** all boxes are marked without evidence or consequence.

**Control:** link each material claim to a test, artifact, telemetry, or exercised procedure.

### Component-ready, workflow-broken

**Failure:** individual services pass tests while stale data or a manual dependency breaks the user outcome.

**Control:** review and test the end-to-end capability.

### Owner in name only

**Failure:** a manager is listed but cannot deploy, stop, restore, or fund the service.

**Control:** define decision rights and prove them through reverse-shadow exercises.

### Documentation dump

**Failure:** the project team transfers files at the end and declares handoff complete.

**Control:** involve operators early, co-own, shadow, reverse-shadow, then transfer authority.

### Pilot credentials become production credentials

**Failure:** broad personal tokens or shared secrets persist after launch.

**Control:** workload identity, least privilege, rotation, environment separation, and access transition.

### Alerting without response capacity

**Failure:** many alerts exist but nobody is accountable or prepared to act.

**Control:** actionable alerts, coverage aligned to promises, routing tests, runbooks, and escalation.

### Rollback fantasy

**Failure:** teams promise rollback after irreversible writes, schema changes, or external actions.

**Control:** distinguish rollback from forward recovery, reconciliation, compensation, and containment.

### Happy-path runbook

**Failure:** documentation describes restart steps but not uncertain outcomes, partial data, vendor failure, or business correction.

**Control:** build runbooks from failure analysis and game days.

### Reliability without data correctness

**Failure:** API availability is high while dashboards and decisions use incomplete or stale records.

**Control:** include freshness, completeness, reconciliation, and business-effect SLIs.

### AI benchmark as production proof

**Failure:** offline model quality is used to justify action authority.

**Control:** evaluate the end-to-end workflow, permissions, human review, adversarial behavior, fallback, and outcomes.

### Conditional go without expiry

**Failure:** accepted launch risks become permanent.

**Control:** owner, compensating control, remediation milestone, expiry, and escalation.

### Hero-based operation

**Failure:** one builder holds context and receives every escalation.

**Control:** rotate support, rehearse scenarios, remove personal dependencies, and test the receiving team.

### Handoff before ownership capacity

**Failure:** a receiving team is assigned a service without staffing, budget, skills, or authority.

**Control:** treat capacity as a launch dependency and adjust scope or operating commitment.

### Silent scope expansion

**Failure:** a read-only assistant gradually gains write permissions or new data without review.

**Control:** capability and permission boundaries, change triggers, policy enforcement, and audit.

## Tradeoffs

- **Launch speed versus evidence:** more evidence reduces uncertainty; excessive generic review delays learning.
- **Standard checklist versus contextual risk:** standards improve consistency; consequence-specific analysis prevents irrelevant theater.
- **Central review versus team ownership:** independent review challenges assumptions; the operating team must retain accountability.
- **Strict blockers versus conditional launch:** blockers protect users; bounded conditional launch can generate needed evidence.
- **Rich observability versus privacy and cost:** telemetry aids operations; sensitive or high-cardinality data requires minimization.
- **High automation versus recoverability:** automation increases speed; human gates may be safer for ambiguous, irreversible actions.
- **Rollback versus forward recovery:** rollback is simple for stateless releases; durable state and external effects often require repair or compensation.
- **Detailed runbooks versus adaptability:** procedures reduce cognitive load; operators still need system models and judgment.
- **Builder support versus true transfer:** a warranty period reduces launch risk; indefinite builder dependence prevents ownership.
- **Shared platform versus local control:** platforms improve consistency; teams need clear escalation for exceptional workloads.

## Construction example: handing off an AI project-risk service

A contractor pilots a service that combines project-platform financials, ERP actuals, schedule versions, estimating history, payroll summaries, and documents to flag schedule and cost risks.

### Capability scope

The first production scope is read-only decision support for selected projects. It generates cited risk summaries for project managers. It does not change commitments, budgets, schedules, payroll, invoices, or payments.

ERP posted actuals remain authoritative. Project-platform financial records retain their declared ownership. Schedule versions retain source and data-date evidence. The AI output is a reviewable proposal.

### Readiness evidence

The team demonstrates:

- canonical project, vendor, commitment, and cost-code mappings;
- project-scoped effective-access tests;
- freshness and completeness SLIs for every source;
- reconciliation between extracted source records and analytical state;
- duplicate, late, missing, and corrected data handling;
- model evaluations across project types and known difficult cases;
- source citations and abstention when evidence is incomplete;
- prompt-injection and document-access tests;
- load and vendor-rate-limit tests;
- dashboards for source freshness, pipeline failure, evaluation drift, user feedback, and cost;
- runbooks for stale schedules, ERP extraction failure, wrong mapping, vendor outage, access leakage, and harmful summary;
- kill switch that disables new AI summaries without removing source access needed for investigation;
- restore and replay exercises;
- unit cost per processed project and budget alerts.

### Ownership

The project-controls or technology product owner owns the capability outcome. A named service team owns operation. Finance and project-operations owners approve semantics. Security owns relevant controls but does not operate the product. The model owner maintains evaluation and change policy. Vendor and budget owners are explicit.

### Handoff

Project engineers and support staff join game days before launch. During reverse-shadow, the receiving team deploys a new version, responds to a stale-data alert, rotates a credential, replays a failed extraction, disables the AI feature, restores metadata, and communicates a simulated incident.

The FDE team remains available for a dated stabilization period. Temporary admin roles and personal tokens are then removed. Remaining limitations—such as manual schedule export for one project type—have owners and expiry.

### Expansion

Moving from recommendations to ERP or project-platform writes requires a new review. It adds stable operation identities, policy validation, idempotency or reconciliation, transaction caps, approval authority, compensation, and stronger audit evidence. Read-only readiness does not automatically justify write access.

## Healthcare operations variation

A health system pilots an AI referral-prioritization assistant. Initial production scope provides cited suggestions to trained coordinators; it does not autonomously change clinical priority or close referrals.

Readiness must include patient-matching validation, minimum-necessary access, clinical safety review, difficult-cohort evaluation, abstention, correction workflow, auditability, downtime operation, retention and deletion, vendor outage, and rapid disablement. The electronic health record remains authoritative for patient and clinical facts.

During reverse-shadow, the receiving clinical and technical teams handle a duplicated referral, revoked access, stale source, suspected unsafe recommendation, provider outage, and rollback or containment decision. A clinical owner must be able to stop the capability independently of the model vendor.

## Interview prompt

> An FDE team built an AI project-risk assistant in eight weeks. It reads financial data from a project platform and ERP, schedule exports, payroll summaries, and project documents. Executives want all project managers using it next month. The prototype runs under two engineers' credentials, has dashboards but no formal SLOs, and has not been tested during source outages. Design the production-readiness review, ownership model, rollout, and operational handoff. Explain what blocks launch and what can be accepted conditionally.

## Worked answer

### 1. Bound the capability

I would define the initial production scope as read-only, cited recommendations for a limited project cohort. I would state authoritative systems, users, data classes, operating hours, exclusions, prohibited actions, acceptable freshness, and manual fallback. Any financial or schedule write is a later capability requiring separate review.

### 2. Name accountable owners

I would require a business owner for the project-risk outcome and a service team with authority to deploy, stop, restore, and operate it. Domain owners approve financial and schedule semantics. Security/privacy, model, vendor, support, and budget responsibilities are explicit.

No accountable operating owner is a launch blocker.

### 3. Replace prototype identity

Personal credentials are a blocker. I would create narrowly scoped workload identities, project-level authorization, secret rotation, environment separation, break-glass controls, and effective-access tests. Temporary human admin access expires after stabilization.

### 4. Define user-centered SLOs

I would define freshness and completeness for each source, availability of cited summaries, correctness of project scoping, and successful processing/reconciliation. Latency alone is insufficient. Error-budget policy determines when expansion stops and reliability work takes priority.

### 5. Test failure and recovery

I would test source outage, timeout after success where external effects exist, duplicate/late records, stale schedules, mapping changes, model/provider failure, prompt injection, revoked users, queue backlog, replay, restore, and kill switch. Runbooks, alerts, escalation, and user communication are exercised in game days.

Untested critical recovery or inability to stop harmful output is a blocker. A limited noncritical dashboard improvement can remain backlog.

### 6. Prove AI workflow readiness

I would freeze representative evaluations across project types, measure citation support, material-risk detection, false escalation, abstention, and human override, and record model/prompt/retrieval versions. The system falls back to source views and human analysis when evidence is incomplete or AI is unavailable.

### 7. Launch progressively

I would shadow first, then launch to a bounded cohort with human review and explicit stop conditions. Expansion depends on data SLOs, evaluation performance, user outcomes, support volume, cost, and incident evidence. No automatic write permission is added.

### 8. Execute handoff

The receiving team co-owns releases and support, observes builders, then leads deployment, incident simulation, credential rotation, replay, restore, kill switch, and communication while builders observe. The final transfer includes service catalog, architecture, data contracts, evaluation suite, dashboards, runbooks, ADRs, costs, vendor escalation, accepted risks, and backlog.

### 9. Handle conditional readiness

A manual schedule export for one bounded project type might be conditionally accepted if freshness is visible, scope is limited, fallback is clear, the owner accepts the risk, and automation has a dated plan. It cannot be silently treated as fully ready.

### 10. Stabilize and remove project dependence

The FDE team supports a defined stabilization period. After exit, temporary credentials and channels are removed, unresolved work has funded owners, and scope changes trigger a delta PRR.

**One-line conclusion:** launch only the capability the organization can own, observe, stop, recover, and improve—then transfer authority through exercised operations rather than a final documentation dump.

## References

- [Google Site Reliability Engineering — Launch Coordination Engineering](https://sre.google/sre-book/launch-coordination-engineering/)
- [Google Site Reliability Workbook — Production Readiness Reviews](https://sre.google/workbook/production-readiness/)
- [Google Site Reliability Engineering — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [CISA — Secure by Design](https://www.cisa.gov/securebydesign)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
