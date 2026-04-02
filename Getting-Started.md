# Getting Started

## Prerequisites

- Go 1.22 or later
- Git

Optional for Docker deployment:
- Docker 24+
- NVIDIA OpenShell (for sandbox deployment)

## Install

### From Go module registry

```bash
go install github.com/prahari-ai/grdl/cmd/prahari@v0.1.0
```

This installs the `prahari` binary into your `$GOPATH/bin`.

### From source

```bash
git clone https://github.com/prahari-ai/grdl.git
cd grdl
make build
```

This produces a `prahari` binary in the project root (~6.5MB, statically compiled, no runtime dependencies).

### Verify installation

```bash
prahari version
# prahari 0.1.0
```

## Your first governance evaluation

### 1. Pick a template

GRDL ships with three governance templates in `examples/templates/`:

```bash
prahari validate examples/templates/enterprise-agent-governance.grdl.yaml
```

Output:
```
✓ Valid GRDL ruleset: Enterprise Agent Governance
  ID: enterprise-agent-governance-v1
  Version: 1.0.0
  Framework: enterprise_policy
  Rules: 11
    - primacy.human_approval_required [critical] → runtime
    - transparency.require_reasoning [high] → runtime
    - accountability.agent_identity [high] → runtime
    - safety.budget_cap [critical] → runtime
    ...
```

### 2. Compile rules into OpenShell YAML

```bash
prahari compile examples/templates/enterprise-agent-governance.grdl.yaml --output-dir ./compiled
```

This produces two files:
- `compiled/openshell-policy.yaml` — merges into any OpenShell sandbox configuration
- `compiled/cfais-runtime.yaml` — configures the CFAIS sidecar engine

### 3. Test an action

Create a test action file (`test.json`):

```json
{
  "action_id": "test-001",
  "action_type": "access_control",
  "agent_id": "my-agent",
  "payload": {
    "action": "grant_permission",
    "target_is_self": true
  }
}
```

Evaluate it:

```bash
prahari evaluate examples/templates/enterprise-agent-governance.grdl.yaml test.json
```

Output:
```json
{
  "verdict": "deny",
  "rule_id": "safety.privilege_escalation_block",
  "rule_name": "Privilege escalation prevention",
  "laws_invoked": ["safety", "primacy"],
  "explanation": "Privilege modifications by agents are prohibited...",
  "evaluation_time_us": 0.85
}
```

The agent tried to grant itself permissions. GRDL blocked it in under 1 microsecond.

### 4. Run the sidecar server

```bash
prahari serve examples/templates/enterprise-agent-governance.grdl.yaml --addr :9700
```

Test with curl:

```bash
# Health check
curl http://localhost:9700/healthz

# Evaluate an action
curl -X POST http://localhost:9700/evaluate \
  -H "Content-Type: application/json" \
  -d '{"action_id":"t1","action_type":"access_control","agent_id":"bot","payload":{"action":"grant_permission","target_is_self":true}}'
```

The sidecar returns 403 for denied actions, 200 for allowed actions.

## Next steps

- [[Writing Custom Rules]] — author your own governance rules
- [[OpenShell Integration]] — deploy inside NVIDIA OpenShell
- [[Governance Templates]] — understand what ships out of the box
- [[GRDL Language Reference]] — full specification of the rule format
