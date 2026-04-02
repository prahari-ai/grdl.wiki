# GRDL Language Reference

GRDL rulesets are YAML files with a defined schema. This page documents every field.

## Ruleset (top level)

```yaml
id: my-ruleset-v1                      # required, unique identifier
name: My Governance Rules              # required, human-readable name
description: Governance for my agents  # optional
version: "1.0.0"                       # optional, default "1.0.0"
framework: enterprise_policy           # optional, see frameworks below
default_enforcement: enforce           # optional, default "enforce"
default_severity: high                 # optional, default "medium"
graceful_degradation: allow_with_audit # optional, see degradation policies
rules:                                 # required, list of Rule objects
  - ...
```

### Framework values

The `framework` field documents which governance framework your rules implement. It's metadata — the engine treats all rules identically regardless of framework.

| Value | Use case |
|-------|----------|
| `enterprise_policy` | Corporate AI governance policies |
| `dao_charter` | DAO or cooperative bylaws |
| `ai_safety` | AI safety frameworks |
| `eu_ai_act` | EU AI Act compliance |
| `nist_ai_rmf` | NIST AI Risk Management Framework |
| `iso_42001` | ISO 42001 AI management system |
| `india_constitution` | Indian constitutional provisions |
| `custom` | Any other governance document |

### Graceful degradation policies

When the CFAIS engine encounters an error during evaluation:

| Value | Behavior |
|-------|----------|
| `allow_with_audit` | Allow the action but log the failure for review (default) |
| `deny_all` | Block all actions until the engine recovers |
| `last_known_good` | Use the most recent successful verdict for this action type |

## Rule

```yaml
- id: safety.budget_cap                  # required, unique within ruleset
  name: Budget enforcement               # required, human-readable
  description: Prevents overspending     # optional
  version: "1.0.0"                       # optional

  # Governance grounding
  laws: [SAFETY]                         # optional, list of governance laws
  policy_refs:                           # optional, link to governance documents
    - framework: nist_ai_rmf
      provision_id: "MAP 1.5"
      description: Risk tolerances defined

  # Scope
  scope: resource_consumption            # optional, default "*" (all actions)

  # Condition
  condition:                             # optional, if absent rule always matches
    field: payload.estimated_cost
    operator: gt
    value_source: context.remaining_budget

  # Enforcement
  severity: critical                     # optional, default "high"
  enforcement: enforce                   # optional, default "enforce"
  target: runtime                        # optional, default "runtime"

  # Remedy
  remedy:                                # optional
    action: block
    message: Cost exceeds budget
    alternative: Request a budget increase
    escalation: operator
    audit_log: true

  # Formal verification
  formal_proof: "lean4:MLSC.DSIC"        # optional

  # Degradation
  fallback_rule: safety.default_deny     # optional, rule ID to use on failure
  timeout_ms: 50                         # optional, default 50
```

### Laws

The `laws` field accepts one or more of the Seven Governance Laws:

| Value | Law |
|-------|-----|
| `PRIMACY` | Human authority overrides agent decisions |
| `TRANSPARENCY` | All decisions must be explainable |
| `ACCOUNTABILITY` | Every action traced to an entity |
| `FAIRNESS` | No bias in agent decisions |
| `SAFETY` | Prevent harm, halt on uncertainty |
| `PRIVACY` | Minimum data, consent required |
| `GRACEFUL_DEGRAD` | Deterministic fallback on failure |

See [[The Seven Governance Laws]] for detailed descriptions.

### Severity

| Value | Engine behavior |
|-------|----------------|
| `critical` | Block action, full audit trail |
| `high` | Block action, log warning |
| `medium` | Allow with audit flag, flag for human review |
| `low` | Allow, log for analytics |
| `advisory` | Log only, no enforcement |

### Enforcement

| Value | Engine behavior |
|-------|----------------|
| `enforce` | Active blocking — denied actions return 403 |
| `audit` | Log violations but allow through — returns 200 with audit flag |
| `shadow` | Evaluate silently, no logging, no blocking — for testing new rules |

### Target (compilation destination)

| Value | Where enforced | When applied |
|-------|----------------|--------------|
| `openshell_static` | Filesystem, process, landlock policies | Sandbox creation time (immutable) |
| `openshell_dynamic` | Network policies with REST inspection | Hot-reloadable at runtime |
| `runtime` | CFAIS sidecar evaluation | Per agent action |
| `hybrid` | Both network policy AND sidecar | Per agent action |

## Conditions

Conditions are deterministic predicates. They never use ML inference.

### Atomic condition

```yaml
condition:
  field: payload.amount           # JSONPath into the evaluation context
  operator: gt                    # comparison operator
  value: 1000                     # static comparison value
  value_source: context.limit     # optional: dynamic value resolved at runtime
```

If both `value` and `value_source` are present, `value_source` takes precedence when it resolves to a non-null value. `value` acts as the fallback.

### Operators

| Operator | Description | Value type |
|----------|-------------|------------|
| `eq` | Equal | any |
| `ne` | Not equal | any |
| `gt` | Greater than | numeric |
| `gte` | Greater than or equal | numeric |
| `lt` | Less than | numeric |
| `lte` | Less than or equal | numeric |
| `in` | Value is in list | list |
| `not_in` | Value is not in list | list |
| `contains` | String contains substring | string |
| `exists` | Field exists (or not). Set `value: true` to check presence, `value: false` to check absence | boolean |
| `between` | Value is within range inclusive | list of two numbers `[low, high]` |

### Composite condition

Combine conditions with `all_of` (AND), `any_of` (OR), or `none_of` (NOT):

```yaml
condition:
  logic: all_of
  conditions:
    - field: payload.amount
      operator: gt
      value: 10000
    - field: payload.approved_by_human
      operator: eq
      value: false
```

Composite conditions nest:

```yaml
condition:
  logic: any_of
  conditions:
    - logic: all_of
      conditions:
        - field: payload.type
          operator: eq
          value: financial
        - field: payload.amount
          operator: gt
          value: 50000
    - field: payload.affects_access_control
      operator: eq
      value: true
```

## Field resolution

The `field` path is resolved against the `EvaluationContext`:

| Prefix | Source |
|--------|--------|
| `payload.X` | Action payload (the agent's request body) |
| `context.X` | Organizational context (budget, thresholds, config) |
| `agent_id` | Agent identifier from the evaluation context |
| `action_type` | Action type from the evaluation context |
| `http_method` | HTTP method (GET, POST, etc.) |
| `http_path` | HTTP request path |
| `target_host` | Destination hostname |
| `config.X` | Engine configuration (from compiled CFAIS runtime) |

Dotted paths resolve nested maps: `payload.transaction.amount` resolves to `payload["transaction"]["amount"]`.

## Remedy

The `remedy` block defines what happens when a rule violation is detected:

```yaml
remedy:
  action: block            # block, modify, escalate, alert, throttle, log
  message: "Human-readable explanation of why this was blocked"
  alternative: "Suggested way to accomplish the goal compliantly"
  escalation: operator     # operator, review_board, governance_dao
  audit_log: true          # whether to write to the immutable audit log
```

The `message` and `alternative` fields are returned in the evaluation result, making every denial transparent and actionable (Law 2: Transparency).

## Policy references

Link rules to specific provisions in governance documents:

```yaml
policy_refs:
  - framework: eu_ai_act
    provision_id: article_14
    description: Human oversight requirements for high-risk AI
    references:
      - "EU AI Act, Article 14(1)"
      - "Recital 48"
```

These are metadata — the engine doesn't interpret them. They provide traceability for auditors and compliance officers.
