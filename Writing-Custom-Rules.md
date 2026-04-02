# Writing Custom Rules

This guide walks through creating governance rules from scratch.

## Step 1: Start with the governance concern

Before writing YAML, articulate the governance question in plain language:

> "Agents should not be able to spend more than their allocated budget without human approval."

Identify which Governance Laws apply:
- **Safety** — preventing resource runaway
- **Primacy** — requiring human approval for the override

## Step 2: Define the scope

What action type does this rule apply to? Scopes are strings you define — they must match the `action_type` field in the evaluation context sent by your application.

```yaml
scope: resource_consumption
```

Common scopes:
- `resource_consumption` — spending, API calls, compute usage
- `access_control` — permission changes, role assignments
- `data_access` — database queries, file reads, API data fetches
- `governance_decision` — voting, proposals, rule changes
- `content_generation` — LLM outputs, document creation
- `tool_invocation` — agent calling external tools
- `treasury_transaction` — DAO/cooperative fund movements
- `agent_delegation` — agent-to-agent task handoffs
- `*` — matches all action types

## Step 3: Write the condition

Conditions are deterministic predicates. Think of them as "when should this rule fire?"

**Simple threshold:**
```yaml
condition:
  field: payload.estimated_cost
  operator: gt
  value_source: context.remaining_budget
```

**Multiple criteria (AND):**
```yaml
condition:
  logic: all_of
  conditions:
    - field: payload.amount
      operator: gt
      value: 50000
    - field: payload.approved_by_human
      operator: eq
      value: false
```

**Any of several triggers (OR):**
```yaml
condition:
  logic: any_of
  conditions:
    - field: payload.action
      operator: in
      value: ["delete_data", "drop_table", "format_disk"]
    - field: payload.affects_production
      operator: eq
      value: true
```

**Checking for missing fields:**
```yaml
condition:
  field: payload.justification
  operator: exists
  value: false   # fires when justification is ABSENT
```

## Step 4: Set severity and enforcement

| Severity | When to use |
|----------|-------------|
| `critical` | Actions that could cause irreversible harm (data deletion, fund transfers, permission escalation) |
| `high` | Actions that violate policy but may be recoverable (budget overruns, unauthorized data access) |
| `medium` | Actions that should be reviewed but can proceed (unusual patterns, edge cases) |

Start with `enforcement: enforce`. Use `enforcement: shadow` to test new rules in production without blocking real traffic — the engine evaluates the rule but doesn't act on it. Promote to `audit` (log but allow), then `enforce` (block) once you're confident.

## Step 5: Write the remedy

Every denial should explain why and suggest an alternative. This is Law 2 (Transparency) in action.

```yaml
remedy:
  action: block
  message: >
    Estimated cost ($5,000) exceeds your remaining budget ($1,000).
    Budget overruns require operator approval.
  alternative: >
    Request a budget increase from your team lead, or reduce the
    scope of this action to fit within the remaining budget.
  escalation: operator
  audit_log: true
```

The `message` and `alternative` are returned to the calling application in the evaluation result. Your application decides how to present them to the user or agent.

## Step 6: Choose the target

Most governance rules should use `target: runtime` — evaluated per request by the CFAIS sidecar. Use `openshell_static` only for infrastructure-level protections that should be locked at sandbox creation.

| Rule type | Target |
|-----------|--------|
| Budget checks, identity verification, PII controls | `runtime` |
| Audit log protection, non-root execution | `openshell_static` |
| API endpoint restrictions with method-level control | `openshell_dynamic` |
| API restrictions AND semantic checks | `hybrid` |

## Complete example

```yaml
- id: finance.large_transaction_approval
  name: Large transaction human approval
  description: >
    Financial transactions above the auto-approval threshold
    require explicit human sign-off before execution.
  laws: [PRIMACY, SAFETY]
  policy_refs:
    - framework: corporate_policy
      provision_id: FIN-003
      description: Transaction approval matrix
  scope: financial_transaction
  condition:
    logic: all_of
    conditions:
      - field: payload.amount
        operator: gt
        value_source: context.auto_approval_limit
      - field: payload.human_approved
        operator: ne
        value: true
  severity: critical
  enforcement: enforce
  target: runtime
  remedy:
    action: escalate
    message: >
      Transaction amount exceeds the auto-approval limit.
      Human approval required before execution.
    alternative: >
      Submit for approval via the finance team's approval workflow,
      or reduce the transaction amount below the threshold.
    escalation: operator
    audit_log: true
  timeout_ms: 20
```

## Testing your rules

### Validate syntax

```bash
prahari validate my-rules.grdl.yaml
```

### Test specific actions

Create JSON files representing actions your agents take:

```json
{
  "action_id": "test-finance-001",
  "action_type": "financial_transaction",
  "agent_id": "agent-procurement",
  "payload": {
    "amount": 75000,
    "currency": "USD",
    "human_approved": false,
    "on_behalf_of": "procurement-team"
  },
  "context": {
    "auto_approval_limit": 50000
  }
}
```

```bash
prahari evaluate my-rules.grdl.yaml test-finance-001.json
```

Expected output: `verdict: deny`, `rule_id: finance.large_transaction_approval`.

### Shadow mode testing

Set `enforcement: shadow` on new rules and deploy them alongside your existing ruleset. Monitor the audit logs to see how often the rule would have fired without actually blocking anything. Once you're confident in the rule's behavior, promote to `enforce`.

## Common patterns

### Require a field to be present

```yaml
condition:
  field: payload.required_field
  operator: exists
  value: false
```
This fires when the field is absent — use it to enforce mandatory metadata.

### Allowlist pattern

```yaml
condition:
  field: payload.tool_name
  operator: not_in
  value_source: context.allowed_tools
```
The action is blocked if the tool is not in the configured allowlist. The allowlist lives in `context` so it can be updated without changing the rule.

### Rate limiting pattern

```yaml
condition:
  field: payload.actions_in_window
  operator: gt
  value_source: context.max_actions_per_window
```
Your application tracks the action count and passes it in the payload. The governance rule enforces the threshold.

### Delegation depth limit

```yaml
condition:
  field: payload.delegation_depth
  operator: gt
  value_source: context.max_delegation_depth
```
Prevents cascading failures in multi-agent systems by limiting how deep agent-to-agent delegation chains can go.
