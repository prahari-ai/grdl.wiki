# FAQ

## General

### What problem does GRDL solve?

NVIDIA OpenShell controls what an AI agent can access (files, network, processes). GRDL controls what an AI agent should be allowed to decide (budget spending, privilege changes, data access, governance votes). These are different layers of trust.

### Is this an alternative to OpenShell?

No. GRDL complements OpenShell. It compiles into OpenShell-native YAML policies and runs as a sidecar inside OpenShell sandboxes. You need both: OpenShell for infrastructure security, GRDL for decision governance.

### Does it work without OpenShell?

Yes. The `prahari serve` command starts a standalone HTTP sidecar that any application can call. The OpenShell integration is the primary deployment target, but the engine is just an HTTP server that accepts JSON and returns verdicts. You can integrate it with Docker, Kubernetes, or any custom runtime.

### What agents does it work with?

Any agent that runs inside an OpenShell sandbox — OpenClaw, Claude Code, Codex, OpenCode, or custom agents. The agent doesn't need modification. OpenShell's network policy routes traffic through the sidecar transparently.

Without OpenShell, any application that can make HTTP POST requests can use the sidecar API.

## Technical

### How fast is it?

Sub-microsecond per evaluation. The Go benchmark reports ~200-500 ns/op depending on hardware. This is orders of magnitude faster than ML-based guardrails (50-200ms per check).

### How much memory does it use?

~3 MB for the engine with loaded rules. The compiled binary is ~6.5 MB. Compare this to Python-based alternatives that consume 50-100 MB.

### Can rules be updated without restarting?

Currently, the sidecar loads rules at startup. Hot-reloading is planned. For now, restart the sidecar process to load updated rules. OpenShell's network policies (the `openshell_dynamic` target) are hot-reloadable by OpenShell itself.

### What happens if the sidecar crashes?

The graceful degradation policy determines behavior. With `deny_all`, all agent actions are blocked until the sidecar recovers. With `allow_with_audit`, actions proceed but are logged for review. The OpenShell health check (`/healthz`) detects sidecar failures and surfaces them in the monitoring TUI.

### Can an agent bypass the sidecar?

Not inside an OpenShell sandbox. The network policy routes all agent traffic through the sidecar. The agent cannot reach external endpoints directly. The governance rules are stored in a read-only filesystem path. The agent runs as a non-root user. All three enforcement layers must be bypassed simultaneously, which is architecturally prevented by OpenShell's Landlock LSM enforcement.

### Why not use an OPA (Open Policy Agent) instead?

OPA uses Rego, a purpose-built policy language. GRDL uses YAML with a fixed schema. The tradeoffs:

- GRDL is simpler — no new language to learn, any YAML-literate person can write rules
- GRDL compiles to OpenShell-native YAML — OPA doesn't have this integration
- GRDL's Seven Laws provide a governance framework, not just a policy engine
- OPA is more expressive for complex logic — GRDL is deliberately limited to deterministic conditions

If your organization already uses OPA, GRDL can coexist. They solve overlapping but different problems: OPA is a general policy engine, GRDL is specifically designed for AI agent governance with the Seven Laws framework.

## Rules and templates

### Can I use GRDL for regulations outside the US/EU?

Yes. GRDL is jurisdiction-agnostic. The `framework` field is metadata — the engine treats all rules identically. Write rules for any regulatory framework, industry standard, or organizational policy.

### Can different agents in the same sandbox have different rules?

Currently, all agents in a sandbox share the same ruleset. Per-agent rulesets would require the sidecar to maintain multiple engine instances keyed by `agent_id`. This is a planned enhancement.

### How do I test a new rule without blocking real traffic?

Set `enforcement: shadow` on the rule. The engine evaluates it but doesn't act on the verdict. Monitor the audit logs to see how often the rule would have fired. Promote to `audit` (log but allow), then `enforce` (block).

### What if two rules conflict?

First-match-deny semantics resolve conflicts deterministically. Rules are evaluated in the order they appear in the YAML file. The first matching rule with `critical` or `high` severity wins. If you want a specific rule to take precedence, place it earlier in the file.

## Licensing and contribution

### Can I use GRDL in my commercial product?

Yes. The core engine is Apache 2.0. You can embed it, modify it, distribute it, and sell products built on it. You must include the Apache 2.0 license notice and cannot use the Prahari trademark.

### What's the difference between core and enterprise?

The core engine (Apache 2.0) provides the GRDL compiler, CFAIS evaluator, sidecar, CLI, and governance templates. This is sufficient for most deployments.

Enterprise modules (BSL 1.1, not yet released) will add RITAM multi-law integrity checking, full KLK.AI seven-module auditing, and Lean 4 formal verification integration. These are for organizations that need advanced fraud detection, Nash equilibrium verification, or provability guarantees.

### How do I contribute?

See [CONTRIBUTING.md](https://github.com/prahari-ai/grdl/blob/main/CONTRIBUTING.md). The most valuable contributions are: new governance templates for different industries and jurisdictions, performance benchmarks, documentation improvements, and runtime integrations beyond OpenShell.
