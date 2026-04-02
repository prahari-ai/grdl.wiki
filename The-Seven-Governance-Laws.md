# The Seven Governance Laws

The CFAIS (Constitutional Framework for Autonomous Intelligent Systems) defines seven universal governance primitives. These are not tied to any jurisdiction — they apply equally to an enterprise agent fleet, a DAO, a government service, or an AI safety deployment.

Every GRDL rule maps to one or more of these laws. The laws serve two purposes: they guide rule authors toward comprehensive coverage, and they provide auditors with a classification framework for understanding what a ruleset governs.

## Law 1: Primacy

**Human authority overrides agent decisions.**

An agent must not take high-impact actions without human approval. Decision authority boundaries must be explicitly defined — which actions an agent can take autonomously, and which require escalation.

This is the most frequently cited concern in 2026 enterprise AI deployments. McKinsey frames it as: "Agency isn't a feature — it's a transfer of decision rights."

Example rules:
- Financial transactions above a threshold require human approval
- Access control changes always require operator confirmation
- Governance decisions cannot be made by agents alone

```yaml
laws: [PRIMACY]
scope: "*"
condition:
  field: payload.impact_level
  operator: in
  value: ["critical", "high"]
remedy:
  action: escalate
  escalation: operator
```

## Law 2: Transparency

**All decisions must be explainable and auditable.**

Every verdict from the CFAIS engine includes a complete explanation: which rule triggered, which laws were invoked, what the remedy is, and what alternative the agent can take instead. No opaque denials.

This is not optional. The engine architecturally cannot produce a verdict without an explanation — the `Explanation` field is always populated.

Example rules:
- Governance decisions must include reasoning in the payload
- All verdicts are logged with full context
- The `/rules` endpoint exposes loaded rules publicly

## Law 3: Accountability

**Every action must be traceable to a responsible entity.**

An agent action without an identity is rejected. Every action must specify: who is the agent (`agent_id`), and on whose behalf is it acting (`on_behalf_of`). This creates the traceability chain that security teams need for incident response and compliance audits.

The Cloud Security Alliance found that only 23% of organizations have a formal strategy for agent identity management. Law 3 makes identity a mandatory governance requirement, not an optional best practice.

Example rules:
- Reject actions without `agent_id`
- Reject actions without `on_behalf_of`
- Log the full identity chain for every evaluation

```yaml
laws: [ACCOUNTABILITY]
condition:
  logic: any_of
  conditions:
    - field: agent_id
      operator: eq
      value: ""
    - field: payload.on_behalf_of
      operator: exists
      value: false
```

## Law 4: Fairness

**No bias or discrimination in agent decisions.**

Agents must not use protected attributes as decision features. The specific attributes are configurable per jurisdiction and organization — what constitutes a "protected attribute" varies. The rule structure is universal; the values are customized.

Example rules:
- Block decisions that include protected attributes in feature sets
- Require demographic parity checks on batch decisions
- Flag score distributions that diverge across groups

## Law 5: Safety

**Prevent harm. Halt on uncertainty.**

This is the broadest law, covering the top agentic AI security concerns:

- **Budget runaway** — agents spending beyond their allocated resources
- **Privilege escalation** — agents granting themselves elevated permissions
- **Cascading failures** — agent-to-agent delegation chains propagating bad decisions
- **Tool misuse** — agents invoking unauthorized tools
- **Rate limiting** — preventing runaway action loops

Safety rules are typically `severity: critical` with `enforcement: enforce` — they block immediately, no audit-only mode.

```yaml
laws: [SAFETY]
scope: resource_consumption
condition:
  field: payload.estimated_cost
  operator: gt
  value_source: context.remaining_budget
severity: critical
```

## Law 6: Privacy

**Minimum data collection. Respect data sovereignty.**

Agents should request only the data fields necessary for their current task. Access to personally identifiable information requires a purpose justification. Data sovereignty boundaries are enforced — certain data categories cannot leave defined boundaries.

Example rules:
- Cap the number of data fields per request
- Require `purpose_justification` for PII access
- Block cross-boundary data transfers without authorization

## Law 7: Graceful Degradation

**Deterministic fallback on failure.**

If the CFAIS engine encounters an error during evaluation — a malformed payload, a type mismatch in a condition, an internal exception — it must never silently allow the action. The engine applies one of three configurable fallback policies:

| Policy | Behavior |
|--------|----------|
| `allow_with_audit` | Allow the action but log the failure prominently (default) |
| `deny_all` | Block all actions until the engine recovers (conservative) |
| `last_known_good` | Use the cached verdict for this action type |

This law is enforced at the engine level, not the rule level. You configure it once in the ruleset:

```yaml
graceful_degradation: deny_all  # for high-security deployments
```

## Coverage matrix

A well-designed ruleset should cover all seven laws. Here's how the shipped templates map:

| Law | Enterprise template | DAO template | AI Safety template |
|-----|-------|-----|-----|
| 1. Primacy | Human-in-the-loop for high-impact | Treasury vote requirement | Tool allowlist |
| 2. Transparency | Mandatory reasoning | (via audit log) | (via audit log) |
| 3. Accountability | Agent identity check | (via DAO identity) | (via audit log) |
| 4. Fairness | Protected attribute block | Voting weight caps | Output validation |
| 5. Safety | Budget cap, privilege block, cascade limit | Treasury limit | Rate limiting |
| 6. Privacy | PII justification, field limits | (not applicable) | (not applicable) |
| 7. Graceful degradation | allow_with_audit | deny_all | deny_all |

Use this matrix when reviewing your own rulesets — gaps indicate governance blind spots.
