# Build versus buy, vendor evaluation, and SaaS integration governance

A system-design interview may sound like a software question but actually be a sourcing question: should the organization build a capability, buy a product, compose managed services, or keep the current process? A strong answer does not choose based on a feature checklist. It identifies which capabilities create strategic leverage, tests whether a vendor can satisfy the real workflow and constraints, and designs the integration so the organization can operate and exit safely.

## Mental model: rent commodities, own differentiators and control points

Treat sourcing as a portfolio of capabilities rather than one binary decision.

- **Build** when the capability encodes differentiated business knowledge, must change rapidly with the organization, or requires control that available products cannot provide.
- **Buy** when the capability is broadly standardized and a credible vendor can operate it more effectively than the organization.
- **Compose** when managed components provide useful primitives but the organization still owns workflow, policy, data contracts, and user experience.
- **Keep or retire** when replacing the current process would cost more than the value created, or when the capability should disappear rather than be automated.

A vendor does not remove engineering responsibility. It changes it. The organization stops owning some implementation details but still owns outcomes, configuration, identity, data quality, integration behavior, user support, compliance, continuity, and the consequences of vendor failure.

The durable control points are usually:

1. canonical business identities and semantics;
2. authorization and policy;
3. integration contracts and reconciliation;
4. observability and operational evidence;
5. export, recovery, and exit procedures.

**Core rule:** buy an implementation only when you can retain enough control over meaning, access, operations, and exit.

## When to use each option

### Build

Prefer building when several of these are true:

- the workflow is a genuine source of competitive advantage;
- requirements change faster than a vendor can support;
- the capability depends on proprietary data or domain logic;
- latency, reliability, residency, safety, or authorization constraints are unusual;
- vendor customization would become a fragile parallel codebase;
- the organization has the people and operating maturity to own the system for years.

Do not confuse “important” with “differentiating.” Payroll is important, but most companies should not build a payroll engine.

### Buy

Prefer buying when:

- the workflow is well understood across the market;
- regulatory or operational complexity is already handled by mature products;
- time-to-value matters more than unique implementation;
- the vendor has credible reliability, security, support, and integration evidence;
- configuration can meet the workflow without excessive customization;
- migration and exit costs are understood.

### Compose

Compose managed services when the capability is differentiated at the workflow layer but commodity at the infrastructure layer. For example, a construction company may own its risk-scoring workflow while using managed identity, queues, object storage, OCR, and foundation-model APIs.

### Keep, simplify, or retire

The correct answer can be “do less.” Preserve the current system temporarily when migration risk exceeds near-term value. Simplify a process before digitizing it. Retire reports, approvals, or fields that no longer support a decision.

## Start with the decision, not the product

Write a one-page decision frame before evaluating vendors:

- What user or business outcome must improve?
- Which capabilities are required to produce it?
- Which requirements are hard constraints?
- Which requirements are preferences?
- What is the current baseline for time, error, cost, risk, and user effort?
- What evidence would justify adoption?
- What would cause a no-go?
- Who owns the decision and the eventual service?

Separate the **business capability** from the **product category**. “Reduce invoice exception resolution from days to hours with a traceable approval record” is a capability outcome. “Buy an AI accounts-payable platform” prematurely selects a solution.

## Capability decomposition

Break the workflow into bounded capabilities. A system may combine different sourcing choices:

| Capability | Possible choice | Reason |
|---|---|---|
| Identity and SSO | Buy/managed | Standardized security capability |
| Project and cost records | Existing SaaS/ERP | Current system of record |
| Domain-specific risk logic | Build | Differentiating policy and data |
| Document extraction | Managed model plus evaluation layer | Commodity inference, local quality ownership |
| Approval workflow | Configure or build | Depends on workflow uniqueness |
| Audit evidence | Build integration/control plane | Cross-system accountability |
| Analytics | Compose | Shared warehouse plus governed semantics |

This avoids purchasing a large suite merely because one module is attractive, and avoids rebuilding commodity foundations around a custom feature.

## Hard constraints before scoring

A weighted score can hide a fatal constraint. Apply gates first:

- required data residency and retention;
- encryption and key-management requirements;
- SSO, MFA, SCIM, role model, and service-account support;
- audit events and exportability;
- accessibility requirements;
- API and webhook availability;
- recovery objectives and tested continuity;
- regulatory obligations and contractual terms;
- permitted model-training and subprocessors;
- deletion, legal hold, and record-preservation behavior;
- minimum portability and exit rights.

A product that fails a hard gate should not win because it has a polished interface.

## Evidence hierarchy

Evaluate claims using progressively stronger evidence:

1. marketing statement;
2. written documentation;
3. live demonstration with the organization's scenario;
4. sandbox test using representative but authorized data;
5. reference customer with similar scale and constraints;
6. contractual commitment;
7. production pilot with measured outcomes;
8. repeatable operational evidence after launch.

Security questionnaires and certifications are inputs, not proof that the configured service meets your threat model. A demo is not proof that APIs preserve idempotency under retries.

## Weighted evaluation

After hard gates, score remaining options against explicit criteria. Use weights derived from the decision frame, not retrofitted to a preferred vendor.

A practical scorecard may include:

- workflow fit and user effort;
- integration and data-model fit;
- security, privacy, and governance;
- reliability, support, and incident transparency;
- implementation and migration effort;
- configurability without fork-like customization;
- total lifecycle cost;
- vendor viability and roadmap fit;
- data portability and exit feasibility;
- measured pilot outcomes.

Record confidence beside every score. A high score based on an untested promise should not equal a slightly lower score supported by production evidence.

## Total lifecycle cost

Compare a common time horizon, often three to five years:

[
TLC = acquisition + implementation + integration + migration + operation + change + risk + exit
]

For a purchased service, include:

- licenses, usage, storage, premium support, environments, and price escalators;
- implementation partners and internal program time;
- connectors, mappings, test environments, observability, and reconciliation;
- migration, cleansing, identity mapping, and training;
- configuration administration and release testing;
- business disruption and duplicate operation during transition;
- data egress, archive, replacement, and termination assistance.

For a built system, include:

- discovery, delivery, security review, and validation;
- cloud and third-party services;
- on-call, incident response, patching, compliance, documentation, and support;
- opportunity cost and key-person risk;
- future migrations and eventual retirement.

Do not claim false precision. Use ranges and sensitivity analysis. Identify which variables—adoption, API volume, implementation delay, vendor price increase, support staffing—can reverse the decision.

## Integration architecture

Place a governed boundary between vendor-specific behavior and domain workflows.

```mermaid
flowchart LR
    U["Users and workflows"] --> D["Domain service"]
    D --> A["Integration adapter"]
    A --> V["Vendor API"]
    V --> W["Webhooks/events"]
    W --> A
    A --> R["Reconciliation and audit"]
```

The adapter should own:

- authentication and credential rotation;
- canonical-to-vendor identity mapping;
- schema translation and version handling;
- idempotency keys and deduplication;
- rate-limit awareness, bounded retries, and backoff;
- timeout classification and uncertain-outcome reconciliation;
- webhook signature validation, replay defense, ordering tolerance, and deduplication;
- raw evidence retention where authorized;
- metrics, traces, audit events, and dead-letter handling.

Keep business policy outside the adapter. This allows a vendor version change or replacement without rewriting the entire workflow.

## Source of truth and field ownership

Create an authority matrix before syncing systems.

| Entity or field | Authoritative system | Allowed writers | Sync direction | Conflict rule |
|---|---|---|---|---|
| Project ID | ERP/project platform | Project administration | Outbound | Reject unknown mappings |
| Vendor invoice status | Approval service | Workflow service | To ERP after approval | State-machine transition |
| Posted amount | ERP | ERP only | Back to analytics | ERP wins |
| AI extraction | Evidence store | Extraction pipeline | Proposal only | Human/validation before posting |
| User role | Identity provider | Identity administration | To SaaS | Disable on source removal |

Avoid unmanaged bidirectional synchronization. If two systems can update the same field, define versioning, precedence, and conflict handling explicitly.

## Identity and access governance

Prefer federation over separate passwords and lifecycle users from the authoritative identity source. Map organizational roles to the vendor's permission model and test the effective permissions, not just configured labels.

Controls should include:

- least-privilege role templates;
- separate human and workload identities;
- short-lived credentials where supported;
- joiner, mover, and leaver automation;
- periodic access review;
- break-glass access with alerting;
- environment separation;
- audit export into the organization's monitoring system.

If the vendor's role model is coarser than the organization's policy, add a gateway or restrict the use case. Do not silently broaden access to make integration easier.

## Data and AI governance

Document the complete data path:

- fields and files sent;
- purpose and lawful/authorized use;
- storage regions and retention;
- encryption and key boundaries;
- subprocessors;
- backup and deletion semantics;
- use of customer data for training or product improvement;
- human review by the vendor;
- export formats and lineage;
- behavior after contract termination.

For AI vendors, separately evaluate model and product behavior:

- version pinning and change notice;
- task-specific quality across relevant cohorts;
- prompt-injection and data-exfiltration controls;
- groundedness, abstention, and human-review paths;
- latency, rate limits, and capacity behavior;
- reproducible evaluation with frozen datasets;
- traceability of prompt, model, retrieval context, output, and decision;
- fallback when the model or provider is unavailable.

A benchmark score does not prove workflow safety. Measure the end-to-end decision and operational consequence.

## Contract and service governance

Architecture assumptions should appear in procurement and contract review. Important areas include:

- service definition and availability measurement;
- support severity, response, and escalation;
- maintenance and material-change notice;
- breach notification and incident cooperation;
- audit evidence and subprocessor notification;
- data ownership, permitted use, deletion, and return;
- API access, quotas, deprecation policy, and version support;
- portability, export frequency, format, and egress cost;
- price protection and usage overages;
- termination assistance and transition period;
- liability, indemnity, and insurance appropriate to risk.

An SLA credit may reimburse a small fee while the business absorbs a major outage. Design continuity based on business impact, not the credit.

## Pilot design

A pilot is a test of the operating model, not a showcase.

Choose a bounded but representative cohort. Define:

- baseline and target outcomes;
- inclusion and exclusion rules;
- data and access boundaries;
- acceptance thresholds and guardrails;
- failure injection and recovery tests;
- user-support and escalation process;
- decision owner and review date;
- migration and rollback plan;
- evidence required for expand, modify, or stop.

Measure adoption and user effort alongside technical metrics. A tool that works but causes shadow spreadsheets or duplicate entry has not succeeded.

## Operations after purchase

Assign a named service owner. Maintain:

- dependency and data-flow inventory;
- runbooks and escalation contacts;
- SLOs for the user-facing capability;
- synthetic checks and reconciliation jobs;
- change calendar and release regression tests;
- cost and license-utilization monitoring;
- quarterly access and integration review;
- vendor risk and roadmap review;
- tested export and continuity procedures.

Vendor status pages are not enough. Observe whether your tenant, integration, and business workflow are healthy.

## Exit plan and reversibility

Design exit before signing:

1. enumerate data, configuration, audit history, attachments, identities, and derived records;
2. confirm export formats preserve meaning and relationships;
3. test exports periodically;
4. retain canonical identities outside the vendor;
5. isolate vendor schemas behind adapters;
6. define archive and legal-retention requirements;
7. estimate replacement, coexistence, and cutover effort;
8. define how automation degrades during transition;
9. require credential revocation and verified deletion at termination.

“An API exists” is not an exit plan. The organization must be able to reconstruct usable state and continue critical operations.

## Failure modes

### Feature-checklist procurement

**Failure:** Teams select the product with the most checked boxes.

**Control:** Start from measurable outcomes, hard constraints, representative scenarios, and evidence confidence.

### Customizing the vendor into a bespoke system

**Failure:** Upgrades become risky and the organization owns a hidden software fork.

**Control:** Prefer configuration, simplify the workflow, keep differentiated logic outside the product, and price customization over its lifecycle.

### Demo-to-production gap

**Failure:** Curated demos hide permissions, data quality, scale, exception, and integration constraints.

**Control:** Run an instrumented pilot with representative data and failure scenarios.

### Shared fields and sync loops

**Failure:** Two systems overwrite each other or repeatedly trigger updates.

**Control:** Declare field-level authority, use versions and idempotency, and reconcile from evidence.

### Timeout after possible success

**Failure:** A retry duplicates an ERP posting or external action.

**Control:** Use a stable operation ID, idempotency key when supported, and status lookup/reconciliation before retrying.

### Vendor outage becomes business outage

**Failure:** Critical workflows stop because no degraded mode exists.

**Control:** Classify criticality, cache only authorized minimum state, queue safe intent, provide manual procedures, and rehearse recovery.

### Authorization drift

**Failure:** Mappings, role changes, or failed deprovisioning broaden access.

**Control:** Automate lifecycle, monitor effective access, export audit events, and review privileges.

### Silent product or AI-model change

**Failure:** Vendor changes schemas, limits, behavior, or models and quality regresses.

**Control:** Require notice where possible, pin versions, run contract and quality regression tests, and canary changes.

### Cost surprise

**Failure:** Seat, API, storage, support, and egress costs grow faster than value.

**Control:** Model unit economics, set budgets and alerts, reconcile invoices, and review unused licenses.

### Paper exit plan

**Failure:** Exports are incomplete, proprietary, or too slow when needed.

**Control:** Test restoration into an independent representation and time the exercise.

## Tradeoffs

- **Speed versus control:** buying can shorten initial delivery but constrains roadmap and failure handling.
- **Standardization versus fit:** standard workflows reduce maintenance; unique workflows may preserve real advantage.
- **Suite versus best-of-breed:** suites reduce integration count but increase concentration and lock-in; specialized products improve fit but expand coordination.
- **Configuration versus custom code:** configuration is upgrade-friendly; custom code is expressive but creates ownership.
- **Single vendor versus portability:** concentration simplifies operations; abstraction and multiple providers add cost and may reduce access to unique features.
- **Rich synchronization versus loose coupling:** deep sync improves experience but expands failure modes; explicit boundaries make recovery easier.
- **Low initial price versus lifecycle cost:** discounts can conceal implementation, expansion, and exit costs.
- **Fast pilot versus representative evidence:** narrow pilots move quickly; unrealistic pilots merely postpone discovery.

## Construction example: selecting an invoice and project-cost workflow

A contractor wants to reduce invoice-entry effort and improve visibility across a project platform, accounting ERP, email, and document storage.

### Decision frame

The desired outcome is not “deploy AI invoice software.” It is:

- capture invoices once;
- route them against the correct project, commitment, and cost code;
- preserve source evidence and approval history;
- prevent duplicate or unauthorized postings;
- surface exceptions quickly;
- keep the ERP authoritative for posted financials.

Hard constraints include SSO, project-level access, auditable approvals, attachment export, APIs, idempotent or reconcilable posting, and no model training on company documents without authorization.

### Capability choices

The company buys commodity OCR and workflow capabilities, keeps the ERP and project platform as systems of record, and builds a thin domain service for project/vendor identity, policy validation, integration orchestration, evidence, and reconciliation.

The domain service creates a stable `invoice_operation_id`. AI extraction produces a proposal, not an accounting fact. Validation checks vendor, purchase order, project, cost code, totals, duplicates, and approval policy. A human resolves low-confidence or policy exceptions.

### Posting path

1. Ingest invoice and record immutable source hash.
2. Resolve canonical vendor, project, and commitment identities.
3. Extract fields and attach model/version evidence.
4. Validate totals and policy.
5. Obtain approval.
6. Submit to ERP with the stable operation ID.
7. If the ERP times out, query by operation ID or business key before retrying.
8. Reconcile ERP state back to the workflow.
9. Publish governed status for project teams and analytics.

### Pilot

Use a bounded set of projects and vendors covering normal invoices, credit memos, duplicate documents, missing commitments, retainage, changed cost codes, and timeout-after-success behavior. Compare baseline touch time, exception rate, duplicate prevention, approval traceability, and user effort. Do not expand until access, recovery, and export tests pass.

### Exit

Regularly export documents, approval history, mappings, configuration, audit events, and external operation IDs into an independent archive. Keep canonical identities and accounting truth outside the purchased workflow so another product can replace it without reconstructing meaning from screenshots.

## Healthcare operations variation

A clinic evaluates a SaaS referral-management platform. The same approach applies, with stronger privacy, patient-safety, retention, and continuity constraints.

The electronic health record remains authoritative for patient and clinical state. The platform may coordinate referral work, but it must not silently invent clinical facts. Match patients using governed identifiers; isolate vendor schemas; apply minimum-necessary access; log disclosures and actions; validate FHIR/API behavior; reconcile referral state; and maintain a downtime procedure for urgent referrals.

A pilot should include duplicate patients, corrected demographics, revoked access, incomplete referrals, external-provider failures, and messages that arrive late or twice. The organization must test data return and deletion, not rely only on contractual language.

## Interview prompt

> A mid-sized contractor is considering buying a SaaS product that uses AI to extract invoices, route approvals, and post approved costs into its ERP. The vendor promises a twelve-week deployment. Design the build-versus-buy decision, evaluation, integration, rollout, operating model, and exit strategy. The ERP sometimes times out after accepting a request, project access is sensitive, and users currently rely on spreadsheets.

## Worked answer

### 1. Clarify outcomes and constraints

I would quantify current invoice volume, touch time, exception categories, duplicate rate, approval delays, and reconciliation effort. The target is faster, traceable processing without duplicate postings or broader access. The ERP remains authoritative for posted financials.

I would gate vendors on identity federation, effective project-level authorization, audit export, API/webhook support, data-use terms, retention/deletion, recovery evidence, and usable export. Only vendors passing those constraints enter weighted evaluation.

### 2. Decompose the capability

OCR and generic workflow are candidates to buy. Project/vendor identity, accounting policy, integration orchestration, reconciliation, evidence, and governed metrics remain organization-owned. This preserves domain control without rebuilding commodity recognition infrastructure.

### 3. Prove claims

I would use scripted scenarios and an authorized sandbox: normal invoices, duplicates, credit memos, missing commitments, changed cost codes, low-confidence extraction, revoked users, rate limits, reordered webhooks, and timeout after ERP success. Scores include evidence confidence and measured user effort, not demo impressions.

### 4. Design the boundary

A domain service sits between workflows and the vendor adapter. It maps canonical identities, validates policy, creates a stable operation ID, records evidence, and controls state transitions. The adapter handles credentials, vendor schemas, retry limits, webhook validation, and observability.

For uncertain ERP outcomes, the system checks by operation ID or business key before retrying. Reconciliation detects missing, duplicate, or divergent records. AI output is a proposal until validation and approval make it eligible for posting.

### 5. Roll out safely

Start with a representative project/vendor cohort. Run existing controls in parallel until acceptance thresholds hold. Track end-to-end cycle time, exception and override rates, duplicate prevention, reconciliation lag, user effort, access violations, reliability, and unit cost. Expand by sticky cohorts so each invoice has one authoritative path.

### 6. Operate and govern

Assign a service owner, SLOs, runbooks, escalation, cost monitoring, access review, integration regression tests, vendor-change review, and continuity drills. Monitor the business workflow, not only vendor availability.

### 7. Preserve exit

Keep canonical identities and ERP truth outside the product. Periodically export and restore documents, approvals, mappings, audit events, configuration, and operation IDs. Contract for API stability, data return, deletion, transition support, and reasonable egress terms.

**One-line conclusion:** buy the commodity workflow only after proving it with representative failures, while retaining control of domain semantics, authorization, reconciliation, operational evidence, and exit.

## References

- [NIST SP 800-161 Rev. 1 — Cybersecurity Supply Chain Risk Management Practices](https://csrc.nist.gov/pubs/sp/800/161/r1/final)
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [CISA — Cloud Security Technical Reference Architecture](https://www.cisa.gov/resources-tools/resources/cloud-security-technical-reference-architecture)
- [OWASP — Software as a Service Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Software_as_a_Service_Security_Cheat_Sheet.html)
- [Cloud Security Alliance — Cloud Controls Matrix](https://cloudsecurityalliance.org/research/cloud-controls-matrix)
- [FinOps Foundation — FinOps Framework](https://www.finops.org/framework/)
- [HL7 FHIR](https://hl7.org/fhir/)
