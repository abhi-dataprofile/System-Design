# System Design

A daily learning path from core distributed systems to production AI, tailored to Forward Deployed Engineer and AI Engineer interviews.

## How to learn

1. Read a lesson's mental model and sketch the design before its worked answer.
2. Answer the interview prompt aloud in 3–5 minutes. Lead with the requirements and a clear decision.
3. Record your answer and questions in [the learning log](learning-log.md).
4. Revisit earlier components when a new lesson exposes a missing assumption.

The running example is a multi-tenant operations assistant: it reads authorized construction or healthcare records, returns cited answers, and proposes actions that require approval. Examples are exercises, not claims about a deployed product.

## Roadmap

| Stage | Components | Goal |
| --- | --- | --- |
| Foundations | requirements, estimates, latency budgets, APIs, data models | Bound the problem |
| Data path | load balancing, caching, queues, databases, indexes, object storage, search | Trace every request |
| Reliability | timeouts, retries, idempotency, backpressure, replication, consistency | Handle partial failure |
| Security | identity, authorization, tenant isolation, encryption, audit | Protect data and actions |
| AI systems | ingestion, retrieval, context, agent state, tools, evaluations, human approval | Build a grounded workflow |
| Operations | deployment, observability, rollouts, cost, incidents | Run and improve it |

### Lessons

- [01 — Requirements and capacity](lessons/01-requirements-and-capacity.md)
- [02 — API boundaries and request lifecycle](lessons/02-api-boundaries-and-request-lifecycle.md)
- [03 — Relational data modeling and indexes](lessons/03-relational-data-modeling-and-indexes.md)
- [04 — Caching and invalidation](lessons/04-caching-and-invalidation.md)
- [05 — Queues, delivery semantics, and idempotent consumers](lessons/05-queues-delivery-semantics-and-idempotent-consumers.md)
- [06 — Load balancing and stateless services](lessons/06-load-balancing-and-stateless-services.md)
- [07 — Object storage and safe document ingestion](lessons/07-object-storage-and-safe-document-ingestion.md)
- [08 — Search indexes and hybrid retrieval](lessons/08-search-indexes-and-hybrid-retrieval.md)
- [09 — Replication, consistency, and failover](lessons/09-replication-consistency-and-failover.md)
- [10 — Identity, authorization, and tenant isolation](lessons/10-identity-authorization-and-tenant-isolation.md)
- [11 — Encryption, secrets, and key management](lessons/11-encryption-secrets-and-key-management.md)
- [12 — Agent architecture, workflow state, and tool boundaries](lessons/12-agent-architecture-workflow-state-and-tool-boundaries.md)
- [13 — AI evaluations, guardrails, and release gates](lessons/13-ai-evaluations-guardrails-and-release-gates.md)
- [14 — Observability for distributed and AI workflows](lessons/14-observability-for-distributed-and-ai-workflows.md)
- [15 — Deployment strategies, feature flags, and safe rollouts](lessons/15-deployment-strategies-feature-flags-and-safe-rollouts.md)
- [16 — Incident response, graceful degradation, and recovery](lessons/16-incident-response-graceful-degradation-and-recovery.md)
- [17 — Capacity planning, cost engineering, and multi-tenant fairness](lessons/17-capacity-planning-cost-engineering-and-multi-tenant-fairness.md)
- [18 — Disaster recovery, backups, and regional continuity](lessons/18-disaster-recovery-backups-and-regional-continuity.md)
- [19 — Data contracts, schema evolution, and integration resilience](lessons/19-data-contracts-schema-evolution-and-integration-resilience.md)
- [20 — Human review systems, approval queues, and operator experience](lessons/20-human-review-systems-approval-queues-and-operator-experience.md)
- [21 — Privacy engineering, retention, and deletion workflows](lessons/21-privacy-engineering-retention-and-deletion-workflows.md)
- [22 — Configuration management, policy engines, and tenant customization](lessons/22-configuration-management-policy-engines-and-tenant-customization.md)
- [23 — Batch processing, stream processing, and change data capture](lessons/23-batch-stream-processing-and-change-data-capture.md)
- [24 — FDE discovery, integration architecture, and phased delivery](lessons/24-fde-discovery-integration-architecture-and-phased-delivery.md)
- [25 — End-to-end capstone: multi-tenant AI operations assistant](lessons/25-end-to-end-capstone-multi-tenant-ai-operations-assistant.md)
- [26 — System-design interview drills, scoring rubric, and answer refinement](lessons/26-system-design-interview-drills-scoring-and-refinement.md)
- [27 — Distributed rate limiting, quotas, and admission control](lessons/27-distributed-rate-limiting-quotas-and-admission-control.md)
- [28 — Distributed locks, leases, fencing tokens, and leader election](lessons/28-distributed-locks-leases-fencing-tokens-and-leader-election.md)
- [29 — Sharding, partitioning, rebalancing, and hot-key mitigation](lessons/29-sharding-partitioning-rebalancing-and-hot-key-mitigation.md)
- [30 — Service discovery, health checking, and resilient routing](lessons/30-service-discovery-health-checking-and-resilient-routing.md)
- [31 — Time, ordering, logical clocks, and causal consistency](lessons/31-time-ordering-logical-clocks-and-causal-consistency.md)
- [32 — Distributed transactions, sagas, compensation, and reconciliation](lessons/32-distributed-transactions-sagas-compensation-and-reconciliation.md)
- [33 — Load testing, chaos experiments, and performance validation](lessons/33-load-testing-chaos-experiments-and-performance-validation.md)
- [34 — AI inference serving, batching, caching, and GPU capacity](lessons/34-ai-inference-serving-batching-caching-and-gpu-capacity.md)
- [35 — Context engineering, prompt assembly, and token budgets](lessons/35-context-engineering-prompt-assembly-and-token-budgets.md)
- [36 — Model registries, artifact lineage, and reproducible AI releases](lessons/36-model-registries-artifact-lineage-and-reproducible-ai-releases.md)
- [37 — Multimodal document intelligence, OCR, layout, and evidence extraction](lessons/37-multimodal-document-intelligence-ocr-layout-and-evidence-extraction.md)
- [38 — Feature stores, point-in-time correctness, and training-serving consistency](lessons/38-feature-stores-point-in-time-correctness-and-training-serving-consistency.md)
- [39 — Online experiments, shadow deployments, and causal measurement](lessons/39-online-experiments-shadow-deployments-and-causal-measurement.md)
- [40 — Model monitoring, drift detection, and production feedback loops](lessons/40-model-monitoring-drift-detection-and-production-feedback-loops.md)
- [41 — Labeling systems, active learning, and gold-dataset maintenance](lessons/41-labeling-systems-active-learning-and-gold-dataset-maintenance.md)
- [42 — Model cascades, ensembles, routing, and abstention under uncertainty](lessons/42-model-cascades-ensembles-routing-and-abstention-under-uncertainty.md)
- [43 — Knowledge graphs, entity resolution, and temporal graph reasoning](lessons/43-knowledge-graphs-entity-resolution-and-temporal-graph-reasoning.md)
- [44 — Digital twins, spatial data, and operational state synchronization](lessons/44-digital-twins-spatial-data-and-operational-state-synchronization.md)
- [45 — AI gateways, provider abstraction, and multi-region control planes](lessons/45-ai-gateways-provider-abstraction-and-multi-region-control-planes.md)
- [46 — Confidential inference, data residency, and sovereign AI deployments](lessons/46-confidential-inference-data-residency-and-sovereign-ai-deployments.md)
- [47 — AI red teaming, adversarial testing, and abuse-resistant system design](lessons/47-ai-red-teaming-adversarial-testing-and-abuse-resistant-system-design.md)
- [48 — AI agent identity, delegated authorization, and workload credentials](lessons/48-ai-agent-identity-delegated-authorization-and-workload-credentials.md)
- [49 — Secure code execution, sandboxing, and untrusted computation](lessons/49-secure-code-execution-sandboxing-and-untrusted-computation.md)
- [50 — Real-time multimodal agents, voice streaming, and interruption handling](lessons/50-real-time-multimodal-agents-voice-streaming-and-interruption-handling.md)
- [51 — Edge AI, offline-first inference, and intermittent-connectivity synchronization](lessons/51-edge-ai-offline-first-inference-and-intermittent-connectivity-synchronization.md)
- [52 — AI cost governance, unit economics, and capacity portfolios](lessons/52-ai-cost-governance-unit-economics-and-capacity-portfolios.md)
- [53 — AI incident response, model rollback, and forensic replay](lessons/53-ai-incident-response-model-rollback-and-forensic-replay.md)
- [54 — Multi-tenant AI platform isolation, noisy neighbors, and fair scheduling](lessons/54-multi-tenant-ai-platform-isolation-noisy-neighbors-and-fair-scheduling.md)
- [55 — Federated learning, privacy-preserving aggregation, and distributed model updates](lessons/55-federated-learning-privacy-preserving-aggregation-and-distributed-model-updates.md)
- [56 — Continual learning, catastrophic forgetting, and safe online adaptation](lessons/56-continual-learning-catastrophic-forgetting-and-safe-online-adaptation.md)
- [57 — Model compression, quantization, distillation, and hardware-aware optimization](lessons/57-model-compression-quantization-distillation-and-hardware-aware-optimization.md)
- [58 — GPU cluster topology, collective communication, and distributed training reliability](lessons/58-gpu-cluster-topology-collective-communication-and-distributed-training-reliability.md)
- [59 — Training-data deduplication, contamination detection, and benchmark integrity](lessons/59-training-data-deduplication-contamination-detection-and-benchmark-integrity.md)
- [60 — Synthetic-data generation, simulation fidelity, and recursive model collapse](lessons/60-synthetic-data-generation-simulation-fidelity-and-recursive-model-collapse.md)
- [61 — Decision intelligence, optimization, simulation, and AI-assisted operations research](lessons/61-decision-intelligence-optimization-simulation-and-ai-assisted-operations-research.md)
- [62 — Human-AI workflow orchestration, case management, and exception operations](lessons/62-human-ai-workflow-orchestration-case-management-and-exception-operations.md)
- [63 — Process mining, conformance checking, and operational bottleneck discovery](lessons/63-process-mining-conformance-checking-and-operational-bottleneck-discovery.md)
- [64 — Semantic layers, metrics contracts, and trustworthy natural-language analytics](lessons/64-semantic-layers-metrics-contracts-and-trustworthy-natural-language-analytics.md)
- [65 — Operational analytics, reverse ETL, and closed-loop decision systems](lessons/65-operational-analytics-reverse-etl-and-closed-loop-decision-systems.md)
- [66 — Data products, platform governance, and federated ownership](lessons/66-data-products-platform-governance-and-federated-ownership.md)
- [67 — Platform engineering, internal developer portals, and golden paths](lessons/67-platform-engineering-internal-developer-portals-and-golden-paths.md)
- [68 — Integration testing, service virtualization, and test-data management](lessons/68-integration-testing-service-virtualization-and-test-data-management.md)
- [69 — Legacy modernization, strangler migrations, and safe system replacement](lessons/69-legacy-modernization-strangler-migrations-and-safe-system-replacement.md)
- [70 — Build versus buy, vendor evaluation, and SaaS integration governance](lessons/70-build-versus-buy-vendor-evaluation-and-saas-integration-governance.md)
- [71 — Enterprise architecture governance, technology standards, and exception management](lessons/71-enterprise-architecture-governance-technology-standards-and-exception-management.md)
- [72 — Application portfolio rationalization, dependency mapping, and technical debt governance](lessons/72-application-portfolio-rationalization-dependency-mapping-and-technical-debt-governance.md)
- [73 — Production readiness reviews, service ownership, and operational handoff](lessons/73-production-readiness-reviews-service-ownership-and-operational-handoff.md)
- [74 — Team topology, Conway's Law, cognitive load, and socio-technical boundaries](lessons/74-team-topology-conways-law-cognitive-load-and-socio-technical-boundaries.md)
- [75 — Quality-attribute scenarios, architecture tradeoff analysis, and design review facilitation](lessons/75-quality-attribute-scenarios-architecture-tradeoff-analysis-and-design-review-facilitation.md)
- [76 — Architecture fitness functions, continuous conformance, and evolutionary architecture](lessons/76-architecture-fitness-functions-continuous-conformance-and-evolutionary-architecture.md)
- [77 — Architecture decision economics, reversibility, real options, and staged commitments](lessons/77-architecture-decision-economics-reversibility-real-options-and-staged-commitments.md)
- [78 — Architecture roadmaps, transition states, dependency-aware sequencing, and benefits realization](lessons/78-architecture-roadmaps-transition-states-dependency-aware-sequencing-and-benefits-realization.md)
- [79 — Technical strategy communication, architecture diagrams, design documents, and executive decision narratives](lessons/79-technical-strategy-communication-architecture-diagrams-design-documents-and-executive-decision-narratives.md)
- Next: FDE discovery, stakeholder mapping, problem framing, and measurable success criteria.

Each lesson includes a mental model, choices, failure modes, a worked example, interview practice, and references where useful. Daily updates should add a substantial lesson or refine an earlier one, update this index, and explain changes. Avoid invented performance claims.
