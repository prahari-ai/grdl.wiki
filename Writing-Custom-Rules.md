# Writing Custom Rules

## Step 1: Articulate the governance concern

> "Agents should not spend more than their allocated budget without human approval."

Laws: Safety (prevent runaway), Primacy (require human override).

## Step 2: Define the scope

```yaml
scope: resource_consumption
```

Common scopes: `resource_consumption`, `access_control`, `data_access`, `governance_decision`, `content_generation`, `tool_invocation`, `treasury_transaction`, `agent_delegation`, `*` (all).

## Step 3: Write the condition

```yaml
condition:
  field: payload.estimated_cost
  operator: gt
  value_source: context.remaining_budget
```

Composite conditions use `all_of` (AND), `any_of` (OR), `none_of` (NOT).

## Step 4: Set severity and enforcement

Start with `enforcement: shadow` to test without blocking. Promote to `audit` (log only), then `enforce` (block) once confident.

## Step 5: Write the remedy

```yaml
remedy:
  action: block
  message: Cost exceeds remaining budget.
  alternative: Request a budget increase or reduce scope.
  escalation: operator
  audit_log: true
```

## Step 6: Choose the target

| Rule type | Target |
|-----------|--------|
| Budget, identity, PII, decisions | `runtime` |
| Audit log protection, non-root | `infrastructure` |
| API endpoint restrictions | `network` |
| API restriction + semantic check | `hybrid` |

## Complete example

```yaml
- id: finance.large_transaction_approval
  name: Large transaction human approval
  laws: [PRIMACY, SAFETY]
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
    message: Transaction exceeds auto-approval limit.
    escalation: operator
    audit_log: true
```

## Testing

```bash
prahari validate my-rules.grdl.yaml
prahari evaluate my-rules.grdl.yaml test-action.json
```

## Common patterns

**Require a field:** `operator: exists, value: false` — fires when field absent.

**Allowlist:** `operator: not_in, value_source: context.allowed_tools` — blocks unlisted tools.

**Rate limit:** `field: payload.actions_in_window, operator: gt, value_source: context.max_actions_per_window`

**Delegation depth:** `field: payload.delegation_depth, operator: gt, value_source: context.max_delegation_depth`
