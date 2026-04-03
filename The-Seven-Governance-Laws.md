# The Seven Governance Laws

CFAIS defines seven universal governance primitives. These are not tied to any jurisdiction or runtime — they apply equally to an enterprise agent fleet, a DAO, a government service, a Gemma 4 local agent, or an OpenClaw assistant.

## Law 1: Primacy

**Human authority overrides agent decisions.** High-impact actions require human approval. Decision authority boundaries must be explicitly defined.

## Law 2: Transparency

**All decisions must be explainable and auditable.** Every verdict includes which rule triggered, which laws were invoked, and what alternative the agent can take. The engine architecturally cannot produce a verdict without an explanation.

## Law 3: Accountability

**Every action must be traceable to a responsible entity.** No anonymous agent actions. Every action must specify `agent_id` and `on_behalf_of`.

## Law 4: Fairness

**No bias or discrimination in agent decisions.** Protected attributes cannot be used as decision features. Configurable per organization.

## Law 5: Safety

**Prevent harm. Halt on uncertainty.** Covers budget runaway, privilege escalation, cascading failures across agent-to-agent delegation chains, tool misuse, and rate limiting.

## Law 6: Privacy

**Minimum data collection. Respect data sovereignty.** Agents request only necessary fields. PII access requires purpose justification.

## Law 7: Graceful Degradation

**Deterministic fallback on failure.** If the engine fails, it never silently allows. Configurable: `deny_all`, `allow_with_audit`, or `last_known_good`.

## Coverage matrix

| Law | Enterprise | DAO | AI Safety |
|-----|-----------|-----|-----------|
| 1. Primacy | Human-in-the-loop | Treasury vote | Tool allowlist |
| 2. Transparency | Mandatory reasoning | Audit log | Audit log |
| 3. Accountability | Agent identity | DAO identity | Audit log |
| 4. Fairness | Protected attrs | Voting caps | Output validation |
| 5. Safety | Budget, privilege, cascade | Treasury limit | Rate limiting |
| 6. Privacy | PII justification | — | — |
| 7. Graceful degrad | allow_with_audit | deny_all | deny_all |
