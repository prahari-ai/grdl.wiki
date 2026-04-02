# Governance Templates

GRDL ships with three governance templates in `examples/templates/`. Clone a template, edit the thresholds and scopes for your organization, compile, deploy.

## Enterprise Agent Governance

**File:** `enterprise-agent-governance.grdl.yaml`
**Framework:** `enterprise_policy`
**Rules:** 11 (9 runtime + 2 static)

Covers the top agent governance concerns identified by McKinsey, Gartner, and CSA in 2026.

| Rule | Law | What it does |
|------|-----|-------------|
| `primacy.human_approval_required` | Primacy | Blocks high-impact actions without human sign-off |
| `transparency.require_reasoning` | Transparency | Rejects governance decisions that lack reasoning |
| `accountability.agent_identity` | Accountability | Rejects actions without agent_id or on_behalf_of |
| `safety.budget_cap` | Safety | Blocks actions exceeding the remaining budget |
| `safety.privilege_escalation_block` | Safety, Primacy | Blocks agents from granting themselves permissions |
| `safety.cascading_action_limit` | Safety | Limits agent-to-agent delegation chain depth |
| `privacy.data_scope_limit` | Privacy | Blocks data requests exceeding field count limits |
| `privacy.pii_access_control` | Privacy, Accountability | Requires purpose justification for PII access |
| `fairness.protected_attribute_block` | Fairness | Blocks decisions using protected attributes |
| `static.audit_log_protection` | Accountability, Transparency | OpenShell: audit logs read-only to agent |
| `static.non_root` | Safety | OpenShell: non-root process execution |

### Key thresholds to customize

These values come from the `context` object in each evaluation request. Set them in your application or configuration:

- `context.auto_approval_limit` — maximum transaction amount for autonomous decisions
- `context.remaining_budget` — current budget balance for the agent
- `context.max_delegation_depth` — maximum agent-to-agent chain length
- `context.max_fields_per_request` — maximum data fields per request

## DAO Governance

**File:** `dao-governance.grdl.yaml`
**Framework:** `dao_charter`
**Rules:** 4 (3 runtime + 1 static)
**Graceful degradation:** `deny_all` (conservative — appropriate for treasury operations)

| Rule | Law | What it does |
|------|-----|-------------|
| `dao.treasury_limit` | Primacy, Safety | Blocks treasury actions above the auto-approval threshold |
| `dao.quorum_check` | Fairness, Accountability | Blocks governance proposals without quorum |
| `dao.member_equity` | Fairness, Primacy | Blocks votes where any member exceeds max voting weight |
| `static.non_root` | Safety | OpenShell: non-root process execution |

### Key thresholds to customize

- `context.treasury_auto_limit` — maximum treasury transaction without governance vote
- `context.quorum_threshold` — minimum participation rate (e.g., 0.33 for 33%)
- `context.max_voting_weight` — maximum weight any single voter can hold

## AI Safety

**File:** `ai-safety.grdl.yaml`
**Framework:** `ai_safety`
**Rules:** 4 (3 runtime + 1 static)
**Graceful degradation:** `deny_all` (conservative — appropriate for safety-critical deployments)

| Rule | Law | What it does |
|------|-----|-------------|
| `safety.output_validation` | Safety, Accountability | Blocks content generation with low safety scores or PII in output |
| `safety.tool_call_allowlist` | Safety, Primacy | Blocks tool invocations not on the approved list |
| `safety.rate_limit` | Safety | Throttles agents exceeding action count per time window |
| `static.non_root` | Safety | OpenShell: non-root process execution |

### Key thresholds to customize

- `context.safety_threshold` — minimum safety score for generated content
- `context.allowed_tools` — list of permitted tool names
- `context.max_actions_per_window` — rate limit ceiling

## Creating your own template

Start by copying the closest existing template:

```bash
cp examples/templates/enterprise-agent-governance.grdl.yaml my-org-rules.grdl.yaml
```

Edit the `id`, `name`, `framework`, and customize rules. See [[Writing Custom Rules]] for a step-by-step guide.

Consider the [[The Seven Governance Laws|Seven Laws coverage matrix]] to identify gaps in your ruleset.
