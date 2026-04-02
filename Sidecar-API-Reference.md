# Sidecar API Reference

The CFAIS sidecar exposes four HTTP endpoints on port 9700 (configurable via `--addr`).

## POST /evaluate

Evaluate an agent action against loaded governance rules.

### Request

```json
{
  "action_id": "unique-action-id",
  "action_type": "resource_consumption",
  "agent_id": "agent-sales-bot",
  "payload": {
    "estimated_cost": 5000,
    "on_behalf_of": "sales-team"
  },
  "context": {
    "remaining_budget": 1000
  },
  "http_method": "POST",
  "http_path": "/api/purchase",
  "target_host": "vendor-api.example.com",
  "target_port": 443
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `action_id` | string | yes | Unique identifier for this action |
| `action_type` | string | yes | Must match a rule `scope` to trigger scope-specific rules |
| `agent_id` | string | no | Agent identifier (required by accountability rules) |
| `payload` | object | no | The action's data — rule conditions evaluate fields within this |
| `context` | object | no | Organizational context: budgets, thresholds, allowlists |
| `http_method` | string | no | HTTP method of the original request |
| `http_path` | string | no | HTTP path of the original request |
| `target_host` | string | no | Destination hostname |
| `target_port` | integer | no | Destination port |

### Response (200 — allowed)

```json
{
  "verdict": "allow",
  "rule_id": "",
  "rule_name": "",
  "laws_invoked": null,
  "explanation": "No governance rules triggered. Action permitted.",
  "evaluation_time_us": 0.45
}
```

### Response (403 — denied)

```json
{
  "verdict": "deny",
  "rule_id": "safety.budget_cap",
  "rule_name": "Resource budget enforcement",
  "laws_invoked": ["safety"],
  "explanation": "Estimated cost exceeds remaining budget...",
  "evaluation_time_us": 0.82,
  "remedy_action": "block",
  "remedy_message": "Cost exceeds remaining budget. Request a budget increase.",
  "alternative": "Reduce scope or request additional budget from operator."
}
```

### Response codes

| Code | Meaning |
|------|---------|
| 200 | Action allowed (verdict: `allow` or `allow_with_audit`) |
| 403 | Action denied (verdict: `deny`) |
| 400 | Malformed request body |

## GET /healthz

Health check for OpenShell sandbox monitoring.

### Response

```json
{
  "status": "healthy",
  "engine_loaded": true,
  "rules_loaded": 9,
  "uptime_s": 3600
}
```

Used by the `HEALTHCHECK` directive in the Dockerfile. OpenShell polls this to verify the sidecar is operational.

## GET /metrics

Evaluation statistics.

### Response

```json
{
  "evaluations_total": 15420,
  "denials_total": 312,
  "denial_rate": 0.0202,
  "uptime_s": 86400,
  "rules_loaded": 9
}
```

## GET /rules

Lists loaded governance rules. Implements Law 2 (Transparency) — the governance configuration is not secret.

### Response

```json
{
  "message": "rule listing available via compiled cfais-runtime.yaml"
}
```
