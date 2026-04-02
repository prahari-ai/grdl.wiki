Welcome to the grdl wiki!
# GRDL — Governance Rule Definition Language

GRDL is a deterministic governance policy engine for autonomous AI agents. It compiles structured YAML rules into two enforcement layers: NVIDIA OpenShell infrastructure policies and a runtime sidecar that evaluates agent decisions in sub-microsecond latency.

**OpenShell controls what agents _can_ do. GRDL controls what agents _should_ do.**

## Why GRDL exists

Autonomous AI agents are being deployed into enterprises, DAOs, and government systems at unprecedented speed. OpenShell (part of NVIDIA's NemoClaw stack) provides infrastructure security — filesystem isolation, network policies, process controls. But infrastructure security cannot answer governance questions:

- Should this agent approve a financial transaction exceeding its budget?
- Can an agent escalate its own permissions?
- Is the agent-to-agent delegation chain deep enough to cause cascading failures?
- Does this data access request include PII without a stated justification?

GRDL fills this gap with a structured rule language, a deterministic evaluation engine, and native OpenShell integration.

## Wiki contents

| Page | Description |
|------|-------------|
| [[Getting Started]] | Install, build, and run your first governance evaluation |
| [[GRDL Language Reference]] | Complete specification of the rule YAML format |
| [[The Seven Governance Laws]] | The universal governance primitives behind CFAIS |
| [[CFAIS Engine Architecture]] | How the deterministic evaluator works internally |
| [[OpenShell Integration]] | How GRDL compiles into OpenShell policies and sidecar config |
| [[Governance Templates]] | Enterprise, DAO, and AI Safety templates explained |
| [[Writing Custom Rules]] | Step-by-step guide to authoring your own governance rules |
| [[CLI Reference]] | All CLI commands with examples |
| [[Sidecar API Reference]] | HTTP endpoints exposed by the CFAIS sidecar |
| [[Design Decisions]] | Why Go, why deterministic, why not ML |
| [[Patent and IP]] | Relationship between patents and open-source code |
| [[FAQ]] | Common questions |

## Quick links

- Repository: [github.com/prahari-ai/grdl](https://github.com/prahari-ai/grdl)
- Install: `go install github.com/prahari-ai/grdl/cmd/prahari@v0.1.0`
- Go package: [pkg.go.dev/github.com/prahari-ai/grdl](https://pkg.go.dev/github.com/prahari-ai/grdl)
- License: Apache 2.0 (core) / BSL 1.1 (enterprise modules)
- Built by [Prahari.ai](https://prahari.ai)
