# Design Decisions

## Why runtime-agnostic

GRDL v0.1.0 compiled only to NVIDIA OpenShell YAML. This limited adoption to the NemoClaw ecosystem.

v0.2.0 introduces a backend interface. The same rules compile to OpenShell, Docker, or standalone HTTP. The compiler separates rules into runtime-agnostic categories (`infrastructure`, `network`, `runtime`) and delegates infrastructure output to the selected backend. The CFAIS sidecar is identical across all backends.

This matters because: Gemma 4 agents run locally on RTX PCs via Ollama. OpenClaw agents run on bare metal. LangChain agents run in Kubernetes. Enterprise agents run in Docker. They all need governance. They don't all need OpenShell.

GRDL is the YAML standard for agent governance. The runtime is a detail.

## Why Go

OpenShell is Go. Go compiles to a static binary (6.5MB, 3MB RAM). Sub-microsecond evaluation with native goroutine concurrency. Contributor-accessible. Right choice for the open-source release.

Rust is planned for the enterprise RITAM module where multi-law mathematical analysis needs zero-cost abstractions.

## Why deterministic, not ML

ML guardrails hallucinate. Deterministic rules don't. Same input, same verdict, every time. Required for regulatory compliance, formal verifiability, and sub-microsecond performance.

ML belongs in the agent (reasoning, planning). Governance over agents should be mathematical.

## Why YAML

OpenShell policies are YAML. Compliance officers can read YAML. Git diffs show exactly what changed. No custom DSL to learn.

## Why first-match-deny

Same semantics as firewall rules. Predictable, debuggable, no ambiguity about conflicting rules.
