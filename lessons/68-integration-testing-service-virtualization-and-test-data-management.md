# Integration testing, service virtualization, and test-data management

A service can pass every unit test and still fail in production because an ERP returns a different status, a webhook is duplicated, a queue reorders events, a document API paginates unexpectedly, an OAuth token expires, or the test dataset never included revised invoices.

Integration testing validates the assumptions at system boundaries. Service virtualization creates controlled substitutes for dependencies that are expensive, unavailable, unsafe, or difficult to force into failure states. Test-data management supplies representative, authorized, reproducible states without copying production risk into every environment.

## Mental model: test the contract, state, and failure behavior at each boundary

Treat verification as layered evidence:

```text
local logic
  -> component with real infrastructure
  -> producer/consumer contract
  -> integration against controlled dependency
  -> critical end-to-end journey
  -> production shadow/canary and reconciliation
```

Each layer should answer a different question:

- Does the logic work?
- Does the component use its database, queue, cache, and runtime correctly?
- Do both sides agree on messages and meaning?
- Does the real protocol and dependency behavior work?
- Does the business journey succeed across boundaries?
- Does it remain safe under production traffic, scale, and failure?

No single “end-to-end” environment proves everything. Reliable systems combine fast narrow tests with a small number of realistic journeys.

## When to use it

Use integration testing when code depends on:

- databases, object stores, caches, queues, or search indexes;
- REST, GraphQL, webhook, file, or event interfaces;
- ERP, CRM, project-management, payment, identity, or clinical systems;
- model providers, vector stores, OCR, or document parsers;
- long-running workflows and external effects;
- schema, policy, authentication, time, ordering, or retries.

Use service virtualization when:

- a sandbox is unavailable or unstable;
- test setup is slow or expensive;
- failures cannot be triggered safely;
- rate limits block parallel tests;
- external data cannot be copied;
- a dependency is not yet built;
- teams need deterministic edge cases.

Do not virtualize away every real integration. A fake proves behavior against the fake. Validate critical assumptions periodically against provider-owned sandboxes or controlled real endpoints.

## Test layers

| Layer | Real parts | Main purpose |
|---|---|---|
| Unit | Function/class | Logic and edge cases |
| Component | Service plus real local dependencies | Persistence, serialization, transactions |
| Contract | Interface examples/specification | Producer-consumer compatibility |
| Integration | Service plus dependency or high-fidelity virtual service | Protocol, auth, state, failure |
| Workflow | Several services and durable orchestration | Coordination, retries, compensation |
| End-to-end | Critical user path across deployed stack | System outcome |
| Non-functional | Production-like topology/load/faults | Capacity, resilience, security |
| Shadow/canary | Production inputs with bounded effects | Real distribution and environment |

Prefer the lowest layer that can expose the risk. Use a full end-to-end test only when the outcome depends on the assembled system.

## Start with an integration risk inventory

For every dependency document:

- owner and criticality;
- protocol and version;
- authentication and authorization;
- request and response schemas;
- semantic assumptions;
- rate and concurrency limits;
- pagination and filtering;
- ordering and delivery;
- timeout and retry behavior;
- idempotency support;
- consistency and propagation delay;
- error taxonomy;
- maintenance windows;
- sandbox differences;
- sensitive data;
- recovery and reconciliation.

Prioritize tests by consequence and uncertainty, not endpoint count.

A “200 OK” test is weak evidence if the dangerous behavior is a timeout after a successful external write.

## Contract tests

Contract tests verify that producer and consumer expectations remain compatible.

### Provider-owned schema tests

The provider publishes OpenAPI, AsyncAPI, protobuf, JSON Schema, or another machine-readable contract and tests implementations against it.

Strength: one canonical interface.

Limit: structural compatibility may miss consumer assumptions.

### Consumer-driven contracts

Consumers publish the interactions they rely on; providers verify them before release.

Strength: protects actual usage and allows independent delivery.

Limit: consumers can encode narrow or incorrect expectations, and a large consumer set can burden providers.

### Semantic contract tests

Test meaning beyond shape:

- currency and units;
- status transitions;
- null versus absent;
- timestamp basis and timezone;
- tenant/project identity;
- revision semantics;
- deletion/tombstone behavior;
- ordering;
- pagination completeness.

A schema can validate `amount: 100` while both sides disagree whether it means dollars, cents, gross, or approved amount.

Contract tests complement integration tests. They do not prove network, credentials, quotas, or actual provider behavior.

## Service virtualization

A useful virtual service can model:

- routes and schemas;
- authentication;
- state transitions;
- pagination;
- asynchronous jobs;
- webhooks;
- eventual consistency;
- duplicate and out-of-order events;
- latency and timeouts;
- rate limits;
- partial failures;
- malformed responses;
- provider version differences.

Virtualization levels:

1. **Stub:** fixed response for a request.
2. **Mock:** verifies expected calls.
3. **Simulator:** stateful domain behavior.
4. **Fault proxy:** alters network behavior around a real dependency.
5. **Record/replay:** reuses captured interactions after sanitization.
6. **Sandbox adapter:** normalizes a provider test environment.

Use the simplest level that represents the risk.

A stateful ERP simulator might accept an invoice post, return a timeout, and later expose the created invoice through lookup. A static mock returning timeout cannot test reconciliation.

## Fidelity and drift

Virtual services drift unless maintained.

Controls:

- generate from provider schemas where helpful;
- run provider conformance tests;
- compare virtual and sandbox responses;
- store representative sanitized fixtures;
- version behaviors;
- track unsupported features;
- run scheduled real-integration probes;
- update after provider releases;
- measure escaped defects caused by divergence.

Do not record production traffic indiscriminately. Captures may include credentials, PHI, contracts, personal data, or licensed content.

Treat recorded responses as sensitive derived data with minimization, redaction, access, retention, and deletion.

## Test-data strategy

Use a portfolio:

| Data type | Strength | Risk |
|---|---|---|
| Hand-crafted fixtures | Precise boundary cases | Narrow and brittle |
| Generated synthetic | Scalable combinations | Unrealistic correlations |
| Simulation | Stateful sequences and failures | Simulator-reality gap |
| Masked production subset | Real shape and correlation | Re-identification and stale consent |
| Provider sandbox data | Real interface semantics | Limited scenarios and reset control |
| Golden cases | Stable regression evidence | Overfitting and maintenance |
| Property-based generation | Broad invariant exploration | Harder diagnosis |
| Mutation/fuzz data | Robustness and security | Noisy, potentially expensive |

Prefer synthetic or hand-crafted data by default. Use masked production-derived data only with explicit purpose, approval, privacy analysis, retention, and deletion propagation.

“Removing names” is not sufficient anonymization. Rare combinations, free text, drawings, images, account numbers, and timestamps can identify people or projects.

## Test-data contracts

A test dataset should declare:

- purpose and target tests;
- schema and semantic version;
- generation or source lineage;
- sensitivity and allowed environments;
- tenant and region;
- expected entities and relationships;
- time anchor;
- deterministic seed;
- known anomalies;
- expected outcomes;
- retention and owner;
- refresh/deprecation policy.

Preserve referential integrity across systems. An invoice fixture must reference an existing project, vendor, commitment, change order, and authorized user when the workflow requires them.

Version the fixture with the test. Do not mutate a shared “golden tenant” unpredictably.

## Time and determinism

Many failures depend on time:

- token expiry;
- SLA deadline;
- business calendar;
- daylight-saving transition;
- month-end close;
- backdated approval;
- retry delay;
- cache expiry;
- delayed webhook;
- data retention.

Inject a clock or use a controlled time service in testable components. Avoid real sleeps. Advance virtual time deterministically.

Record:

- random seed;
- clock start;
- timezone;
- calendar version;
- workflow and policy versions;
- dependency behavior profile.

Determinism improves debugging, but also run randomized schedules and fault sequences to explore concurrency.

## Stateful workflows

Test complete state transitions, not only requests.

For a long-running invoice workflow:

1. receive document;
2. extract fields;
3. validate totals;
4. retrieve contract and commitment;
5. propose exception;
6. human approves exact action;
7. external post times out after possible success;
8. duplicate queue delivery arrives;
9. reconciliation finds external record;
10. final state and audit close correctly.

Assertions should include:

- one business effect;
- correct workflow state;
- durable event history;
- valid approval binding;
- no cross-tenant access;
- correct user-visible status;
- reconciliation evidence;
- safe retries after restart.

## Environment strategy

### Local/component environment

Use containers or lightweight real dependencies for databases, queues, caches, object stores, and search when practical. This exposes serialization, transaction, migration, and query behavior.

### Ephemeral preview

Create per-change environments with isolated synthetic datasets, short-lived credentials, restricted egress, quotas, and automatic cleanup.

### Shared integration

Useful for expensive dependencies, but susceptible to test collisions. Namespace every resource, allocate leases, and reset state.

### Provider sandbox

Validate auth, protocol, and real behavior. Document differences from production: rate limits, data model, features, latency, webhooks, and eventual consistency.

### Staging

Use for assembled critical journeys and operations, not as a claim of production equivalence.

### Production validation

Use read-only probes, shadow evaluation, canaries, or synthetic transactions with explicit markers and cleanup. Never let tests create uncontrolled financial, customer, or clinical effects.

## Isolation and cleanup

Each test run needs:

- unique run ID;
- tenant/project namespace;
- dedicated identity and permissions;
- resource prefix;
- operation/idempotency keys;
- start and expiry time;
- cleanup manifest;
- observable owner.

Cleanup must be idempotent and reconciled. A failed test should not leave users, tasks, buckets, queues, webhooks, or cloud resources indefinitely.

Do not use broad recursive deletion. Delete only resources recorded in the run manifest and verify scope.

## Testing external side effects

Classify operations:

- read-only;
- reversible;
- compensatable;
- irreversible;
- legally or financially consequential.

In lower environments, route writes to virtual destinations. In provider sandboxes, use clearly marked test accounts. In production, test only authorized bounded effects with approval and reconciliation.

For email/SMS, use sink domains or captured inboxes. For ERP, use a sandbox company. For healthcare, never send test messages into clinical workflows unless an approved simulation environment exists.

Compensation is not cleanup when a real side effect occurred. A refund, reversal, or correction is another auditable business action.

## Fault injection

Test:

- connection refusal;
- DNS failure;
- TLS/certificate error;
- slow response;
- timeout before send;
- timeout after send;
- truncated response;
- 429 and retry-after;
- 5xx;
- partial batch success;
- duplicate event;
- out-of-order event;
- poison message;
- stale read;
- webhook loss;
- token expiry;
- provider schema drift;
- disk or queue saturation.

Inject faults at controlled boundaries and verify user-visible truth, retry budgets, circuit breakers, idempotency, reconciliation, and alerts.

Do not run unbounded chaos against shared or production systems without scope, abort conditions, and ownership.

## AI integration tests

AI workflows add nondeterminism and multiple artifacts.

Test:

- model/provider unavailability;
- output schema violations;
- context truncation;
- retrieval authorization;
- wrong or stale document revision;
- prompt injection in source content;
- tool proposal validation;
- model alias change;
- rate limit and fallback;
- safety abstention;
- token and latency budget;
- human-approval binding;
- replay under recorded release bundle.

Use deterministic validators for citations, schema, policy, identity, and side-effect counts. Use task evaluations for semantic quality. Do not assert exact prose unless wording is itself contractual.

Virtual model responses are useful for workflow states; real model evaluation is still required for quality.

## Non-functional integration evidence

Include:

- load and burst tests;
- soak tests;
- failover;
- backup/restore;
- queue redelivery;
- database migration;
- connector quota exhaustion;
- security and authorization tests;
- privacy/deletion propagation;
- regional policy;
- cost bounds;
- observability and alert delivery.

A functionally correct workflow can be unusable if a provider sandbox hides production latency or quota behavior.

## Release gates and ownership

Each test suite needs an owner, purpose, expected duration, flake budget, and response to failure.

Possible gates:

- unit/component on every change;
- consumer contracts before merge;
- provider verification before release;
- integration suite on relevant change;
- critical journey before promotion;
- nightly edge/fault suite;
- scheduled sandbox conformance;
- performance and recovery before major release;
- canary evaluation in production.

Quarantine is not a permanent solution for flaky tests. Track flake rate, root cause, and repair deadline.

Failures should link to artifacts: logs, traces, request/response digests, workflow history, dataset version, dependency profile, and seed—without exposing sensitive payloads.

## Failure modes

| Failure mode | Defense |
|---|---|
| All dependencies are mocked | Real component dependencies and scheduled sandbox tests |
| Mock returns only happy-path JSON | Stateful simulation and fault profiles |
| Contract test validates shape, not meaning | Semantic examples and domain invariants |
| Shared test tenant causes collisions | Per-run namespace, lease, and cleanup |
| Test sleeps for retries | Injected clock and virtual time |
| Timeout test assumes no external write | Outcome-unknown state and reconciliation |
| Production copy leaks sensitive data | Synthetic default and governed derivation |
| Masking breaks relationships | Referentially consistent generation/tokenization |
| Golden dataset silently mutates | Immutable version and digest |
| Provider sandbox differs from production | Difference register and bounded production probes |
| Record/replay stores secrets or PHI | Minimize, redact, classify, retain, and delete |
| E2E suite is slow and flaky | Small critical journeys plus lower-layer coverage |
| Passing test leaves cloud resources | Run manifest, TTL, idempotent cleanup |
| Parallel tests share idempotency key | Run-scoped logical identities |
| AI test asserts exact prose | Structural/policy validators and semantic evals |
| Virtual model hides real quality regression | Real-model versioned evaluation |
| Test email reaches customer | Sink destination and egress policy |
| Compensating real action called cleanup | Audited business compensation |
| Flaky test is ignored indefinitely | Flake SLO, owner, and repair deadline |
| Test passes but no telemetry exists | Assert traces, business events, and alerts |

## Tradeoffs

| Choice | Benefit | Cost or risk |
|---|---|---|
| Real dependency | Highest interface fidelity | Slow, costly, unstable |
| Virtual service | Fast and controllable | Drift and false confidence |
| Shared integration environment | Lower cost | Contention and state leakage |
| Ephemeral environment | Isolation and reproducibility | Provisioning time and cost |
| Hand fixtures | Clear intent | Narrow coverage |
| Generated data | Broad scenarios | Unrealistic relationships |
| Masked production data | Realistic distributions | Privacy and governance burden |
| Consumer-driven contract | Protects usage | Provider verification complexity |
| Provider schema test | Central consistency | Misses consumer semantics |
| Broad E2E suite | System confidence | Flakiness and poor diagnosis |
| Narrow layered suite | Fast, local failures | Requires disciplined risk mapping |
| Recorded response | Repeatable real shape | Staleness and sensitive content |
| Fault injection | Recovery evidence | Test complexity and blast radius |

## Construction example: invoice-to-ERP integration

A construction AI system reads invoice PDFs, extracts totals, checks project commitments and change orders, routes discrepancies for approval, and posts an approved record to an ERP.

The test portfolio includes:

- hand-crafted invoices with tax, retainage, rounding, missing pages, duplicates, and revised versions;
- synthetic project, vendor, commitment, change-order, and user identities;
- a real PostgreSQL database, queue, object store, and search service in component tests;
- consumer/provider contracts for project-management and ERP adapters;
- a stateful ERP simulator with pagination, eventual lookup, rate limiting, and timeout-after-create;
- a document service simulator that delivers duplicate and out-of-order webhooks;
- provider sandbox tests for OAuth, schema, status, and idempotency behavior;
- real-model evaluations for OCR and extraction quality;
- critical end-to-end journeys in an ephemeral environment.

One test approves an invoice, causes the ERP create call to succeed but the response to time out, restarts the worker, redelivers the queue message, and delays ERP lookup. The expected result is one external invoice, one stable operation ID, an interim outcome-unknown UI state, later reconciliation, and a complete audit trail.

Another test changes the source invoice revision after approval. Execution must reject the stale approval and return to review.

No production project documents enter preview environments. A small approved masked corpus, if used, is tokenized consistently across project, vendor, and invoice relationships and has deletion/expiry controls.

## Healthcare operations variation

A healthcare operations workflow may coordinate documents, authorization, scheduling, discharge tasks, and messaging.

Use synthetic patients and approved simulation environments by default. Verify patient/encounter identity, PHI access, minimum necessary data, role boundaries, duplicate events, clinical-versus-operational authority, downtime, and audit.

Virtual services must not create confidence about clinical validity. Real clinical integration testing requires approved environments, governance, and representative workflows without uncontrolled patient-care effects.

## Interview prompt

**Design an integration-testing and test-data platform for a construction AI workflow that reads invoices and project records, uses OCR/LLMs, requires human approval, and posts to an ERP. External sandboxes are slow, webhooks duplicate, APIs rate-limit, and an ERP timeout may occur after a successful write. Production documents are sensitive. Adapt the design to healthcare operations.**

## Worked answer

1. **Inventory boundaries and risks.** List dependencies, protocols, semantics, identity, state, quotas, failure behavior, and consequence.
2. **Layer the tests.** Use unit logic, real local components, contracts, controlled integrations, a few critical journeys, non-functional evidence, and bounded production validation.
3. **Test semantics.** Verify units, status, revision, time, deletion, ordering, and idempotency—not only schema.
4. **Virtualize deliberately.** Use simple stubs for fixed reads, stateful simulators for workflows, and fault proxies for network behavior; verify drift against sandboxes.
5. **Manage test data.** Prefer synthetic, preserve relationships, version fixtures, control time/seeds, and govern any production-derived data.
6. **Isolate runs.** Create unique tenant/resource namespaces, identities, operation keys, TTLs, and cleanup manifests.
7. **Prove uncertain outcomes.** Simulate success followed by timeout, restart/redelivery, delayed lookup, and reconciliation to exactly one business effect.
8. **Test AI separately and assembled.** Use virtual outputs for workflow states, real-model evaluations for quality, and deterministic policy/citation/tool validators.
9. **Exercise failures.** Inject latency, 429, 5xx, token expiry, duplicates, order changes, stale reads, schema drift, and partial batches.
10. **Gate releases by risk.** Run fast contracts on change, relevant integrations before release, scheduled sandbox conformance, and canary evidence.
11. **Make failures diagnosable.** Retain versions, seed, virtual profile, run ID, sanitized logs/traces, workflow state, and result digests.
12. **Adapt to healthcare.** Use synthetic patients, PHI controls, approved simulators, clinical authority boundaries, audit, and no uncontrolled care effects.

**One-line conclusion:** Trustworthy integration testing combines contract evidence, real local infrastructure, stateful virtual dependencies, governed test data, and a small number of production-like journeys that prove safe behavior under failure—not merely successful happy-path calls.

## References

- [Pact documentation — consumer-driven contract testing](https://docs.pact.io/)
- [Testcontainers documentation](https://testcontainers.com/)
- [WireMock documentation](https://wiremock.org/docs/)
- [Toxiproxy](https://github.com/Shopify/toxiproxy)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [AsyncAPI Specification](https://www.asyncapi.com/docs/reference/specification/latest)
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework)
- [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)
