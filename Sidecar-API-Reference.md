# Sidecar API Reference

The CFAIS sidecar exposes four HTTP endpoints.

## POST /evaluate

Evaluate an agent action. Returns 200 (allow) or 403 (deny).

Request:
```json
{
  "action_id": "unique-id",
  "action_type": "resource_consumption",
  "agent_id": "agent-name",
  "payload": {"estimated_cost": 5000, "on_behalf_of": "team"},
  "context": {"remaining_budget": 1000}
}
```

Response (deny):
```json
{
  "verdict": "deny",
  "rule_id": "safety.budget_cap",
  "rule_name": "Resource budget enforcement",
  "laws_invoked": ["safety"],
  "explanation": "Cost exceeds remaining budget...",
  "evaluation_time_us": 0.82,
  "remedy_action": "block",
  "alternative": "Request a budget increase."
}
```

## GET /healthz

```json
{"status": "healthy", "engine_loaded": true, "rules_loaded": 9, "uptime_s": 3600}
```

## GET /metrics

```json
{"evaluations_total": 15420, "denials_total": 312, "denial_rate": 0.0202, "uptime_s": 86400}
```

## GET /rules

Lists loaded rules for transparency (Law 2).
