# Spine & Edge Agent Architecture

> Institutional intelligence at enterprise scale — without frontier model costs at every request.

## What This Is

A concept architecture for enterprise agent systems that separates the intelligence layer from the execution layer. The core insight is that **intelligence should be manufactured centrally and distributed cheaply**, not purchased per token at scale.

Most enterprise agent architectures today route every request through expensive frontier models. This one doesn't.

---

## The Core Idea

Two layers with fundamentally different cost profiles:

**The Spine** — powerful, central, not scaled horizontally
- Synthesizes institutional knowledge from all company systems
- Fine-tunes and distills lightweight edge models on company-specific knowledge
- Monitors edge agent confidence and failure patterns
- Handles the genuine escalations that need real reasoning
- Pays for itself through the leverage it creates across thousands of edge interactions

**The Edge** — cheap, fast, scaled on Kubernetes
- Small fine-tuned models pre-enriched with institutional context from the spine
- Deterministic workflow engine handles the majority of request paths
- Confidence-scored — knows when to escalate
- AI inference accounts for less than 10% of total compute cost

---

## Why The Economics Work

A realistic enterprise request distribution:

| Tier | % of requests | Cost per request |
|---|---|---|
| Workflow / small model | ~75% | ~$0.001 |
| Mid-tier model | ~20% | ~$0.010 |
| Spine / frontier escalation | ~5% | ~$0.100 |

Versus routing everything through a frontier API: **10–25x cost reduction** at equivalent quality for internal enterprise workloads.

The spine costs are amortized across all edge interactions. You pay frontier model prices once, centrally — not per request at scale.

---

## Why Kubernetes Makes Sense Here

Previous attempts to justify Kubernetes for agent workloads failed because AI inference dominated the cost and K8s added complexity without proportional benefit.

This architecture inverts that ratio. When AI inference is under 10% of compute, Kubernetes is scaling cheap deterministic workloads — workflow engines, integration buses, caching layers, response assembly. That is exactly what Kubernetes was designed for.

```
Kubernetes cluster
|
|-- Spine (dedicated, not K8s scaled)
|    |-- Powerful model instance(s)
|    |-- Knowledge synthesis jobs
|    |-- Fine-tuning pipeline
|    `-- Escalation handler
|
`-- Edge (K8s scaled)
     |-- Intent classifier pods
     |-- Workflow engine pods
     |-- Small model inference pods    (KEDA scaled on queue depth)
     |-- Integration bus pods
     |-- Cache / retrieval pods
     `-- Response assembly pods
```

---

## The Knowledge Layer Is The Product

A small fine-tuned model with deep institutional knowledge consistently outperforms a frontier model with no company context for internal enterprise use. The frontier model's broad knowledge is largely irrelevant — and expensively priced — inside a corporate domain.

Two propagation mechanisms:

- **Fine-tuning** — for stable institutional knowledge (policies, processes, org structure). Hours to days to propagate.
- **Dynamic context injection** — for fast-changing information (recent decisions, current status). Real-time.

> **Primary failure mode:** knowledge freshness. A system that confidently answers with stale information is worse than one that admits uncertainty. The spine must monitor staleness and trigger updates proactively.

---

## What This Is Not

This is not primarily an AI product. It is an **institutional knowledge and workflow system with a thin, tiered AI layer on top**. That design philosophy is what makes the economics work.

The AI is the interface and the decision layer — not the engine.

---

## Key Design Decisions Still Open

- **Horizontal vs vertical** — platform for any enterprise, or deep vertical in one domain (HR, legal, finance, support)? Vertical almost certainly wins for initial ROI given knowledge freshness is much more manageable in a narrow domain.
- **Escalation threshold calibration** — the confidence scoring logic is where most product quality lives. Ongoing tuning problem, not a one-time build.
- **Enterprise integration surface** — pre-built connectors for common systems (Salesforce, SAP, Workday, ServiceNow) are a prerequisite for scale. The integration surface is the primary implementation cost driver.

---

## Reference Document

`spine_and_edge_architecture.docx` — full writeup covering problem framing, architecture detail, cost breakdowns, competitive position, and open questions.

---

## Status

Concept phase. Capturing the architecture philosophy and economic rationale before design begins.
