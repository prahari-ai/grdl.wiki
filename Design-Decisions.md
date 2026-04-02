# Design Decisions

## Why Go

The CFAIS sidecar sits in the hot path of every agent action. Language choice directly impacts latency, memory, and deployment complexity.

| Factor | Python | Go | Rust |
|--------|--------|-----|------|
| Evaluation latency | ~12 μs (single-threaded) | < 1 μs (concurrent) | < 0.5 μs |
| Memory footprint | 50-100 MB (runtime + deps) | 3 MB | 2 MB |
| Binary size | N/A (needs interpreter) | 6.5 MB | ~4 MB |
| Startup time | 1-2 seconds | < 20 ms | < 10 ms |
| Concurrency model | GIL (serialized) | Goroutines (native) | async (native) |
| Deployment | pip install + deps | Single binary | Single binary |
| OpenShell ecosystem match | No | Yes (OpenShell is Go) | No |
| Contributor accessibility | High | High | Low |

Go was chosen because it matches the OpenShell ecosystem (lowering PR acceptance barriers), provides sub-microsecond evaluation with native concurrency, deploys as a single static binary, and has a lower contributor onboarding barrier than Rust.

Rust would be appropriate for the enterprise RITAM module where multi-law mathematical analysis on high-throughput transaction streams requires zero-cost abstractions. That's a future consideration.

## Why deterministic, not ML

Every existing agent guardrails system uses ML models. NeMo Guardrails uses Colang with LLM-driven evaluation. Most prompt injection detectors use transformer classifiers.

GRDL takes the opposite approach. The governance engine uses zero ML. Every evaluation is a deterministic condition tree traversal.

The reasoning:

**Reproducibility.** Regulatory compliance requires that the same action under the same conditions always produces the same verdict. ML models drift, retrain, and produce probabilistic outputs. Deterministic rules produce identical results every time.

**Auditability.** A compliance officer can read the YAML rules and understand exactly what will be blocked. There are no model weights to interpret, no attention patterns to visualize, no feature importance to debate.

**Formal verifiability.** Deterministic condition trees can be mathematically proven correct. The underlying CFAIS framework has 9 theorems formally verified in Lean 4. You cannot formally verify an ML model's governance decisions.

**Performance.** No inference latency. Sub-microsecond evaluation. ML-based guardrails add 50-200ms per check.

**No hallucination.** ML guardrails can hallucinate — classifying a safe action as dangerous or vice versa. Deterministic rules cannot hallucinate. They either match or they don't.

**The right layer for ML.** ML belongs in the agent itself — for reasoning, planning, language understanding. Governance over agents should be mathematical. You don't want your guardrails to be as unpredictable as the system they're guarding.

## Why YAML

GRDL rules are YAML because:

- NVIDIA OpenShell policies are YAML — same format, same mental model for operators
- YAML is readable by non-engineers — compliance officers, auditors, and executives can review governance rules directly
- YAML is version-controllable — rules go through the same Git PR review process as infrastructure code
- YAML is diffable — when a rule changes, the diff shows exactly what changed in human-readable format

JSON was considered and rejected because it's less readable for the multi-line `description` and `message` fields that are essential for Law 2 (Transparency).

A custom DSL (like NeMo Guardrails' Colang) was considered and rejected because it creates a learning barrier and tooling dependency. YAML works with every editor, every CI pipeline, every Git workflow.

## Why first-match-deny

The evaluation semantics are: rules are checked in order; the first matching rule with `critical` or `high` severity produces a `deny` verdict and stops evaluation.

This is the same semantics as iptables, AWS Security Groups, and firewall rules. It's predictable and debuggable — if an action is denied, you know exactly which rule caused it because evaluation stopped there.

The alternative (evaluate all rules, aggregate verdicts) creates ambiguity: what happens when one rule says deny and another says allow? Priority schemes add complexity without adding governance value.

## Why out-of-process

The governance rules live in `/sandbox/cfais-rules` which is read-only to the agent. The sidecar binary is in `/usr/local/bin` which is also read-only. The agent cannot modify, bypass, or inspect its own governance configuration.

This matters because: a compromised agent (via prompt injection, tool misuse, or adversarial input) cannot disable its own guardrails. The guardrails are enforced by the infrastructure surrounding the agent, not by the agent itself.

OpenShell's architecture already endorses this principle for infrastructure security. GRDL extends it to governance.

## Why jurisdiction-agnostic

The word "constitution" in CFAIS (Constitutional Framework for Autonomous Intelligent Systems) is deliberately abstract. In GRDL, a "constitution" can be:

- A national constitution (India, EU Charter)
- A corporate compliance policy (SOX, HIPAA)
- A DAO charter
- An AI safety framework (NIST AI RMF, ISO 42001)

The engine doesn't interpret the `framework` or `policy_refs` fields — they're metadata for auditors. The engine only cares about conditions, operators, and values.

This makes GRDL universally adoptable. An enterprise in New York and a cooperative in Karnataka can use the same engine with different rulesets. The governance concerns (budget limits, privilege escalation, data access) are universal. The specific thresholds and policy references are local.
