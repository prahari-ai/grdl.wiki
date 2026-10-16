# Governance Templates

Four templates ship in `examples/templates/`. Clone, customize, compile to any backend.

## Enterprise Agent Governance

**File:** `enterprise-agent-governance.grdl.yaml` | **Rules:** 11 (9 runtime + 2 infrastructure)

| Rule | Law | Controls |
|------|-----|----------|
| `primacy.human_approval_required` | Primacy | Blocks high-impact actions without human sign-off |
| `transparency.require_reasoning` | Transparency | Rejects governance decisions lacking reasoning |
| `accountability.agent_identity` | Accountability | Rejects actions without agent_id or on_behalf_of |
| `safety.budget_cap` | Safety | Blocks actions exceeding remaining budget |
| `safety.privilege_escalation_block` | Safety, Primacy | Blocks self-permission grants |
| `safety.cascading_action_limit` | Safety | Limits agent-to-agent delegation depth |
| `privacy.data_scope_limit` | Privacy | Caps fields per data request |
| `privacy.pii_access_control` | Privacy | Requires justification for PII access |
| `fairness.protected_attribute_block` | Fairness | Blocks protected attributes in decisions |
| `static.audit_log_protection` | Accountability | Audit logs read-only to agent |
| `static.non_root` | Safety | Non-root process execution |

## DAO Governance

**File:** `dao-governance.grdl.yaml` | **Rules:** 11 | **Degradation:** `deny_all`

| Rule | Controls |
|------|----------|
| `dao.treasury_limit` | Treasury actions above threshold require vote |
| `dao.quorum_check` | Blocks proposals without quorum |
| `dao.member_equity` | Caps maximum voting weight |
| `cfais.ai_vote_inputs_present` | The proportionality bound cannot be checked without both weights, so the vote is rejected rather than counted unchecked. |
| `cfais.ai_vote_transparency` | Every AI governance action must produce its reasoning chain, data inputs and decision criteria. |
| `cfais.ai_layer_restriction` | AI agents may participate in L0 (general members) with bounded weight. Participation in L1-L3 requires explicit multi-layer approval. |
| `cfais.ai_proportionality` | w_AI(a) <= alpha * w_human(s_a). Rejects any AI vote whose weight exceeds alpha times the human-equivalent weight for the same stake. |
| `cfais.reversibility_flag_required` | Execution must declare whether AI votes were decisive. |
| `cfais.reversibility_hold` | A decision in which AI votes were decisive is not executed until the reversibility window has passed, so humans can still trigger a re-vote. |
| `cfais.revote_eligibility` | Members may trigger a re-vote on a decision where AI votes were decisive, within the window, requested by a human, with no AI participants. |
| `static.non_root` | Non-root execution |

## AI Safety

**File:** `ai-safety.grdl.yaml` | **Rules:** 4 | **Degradation:** `deny_all`

| Rule | Controls |
|------|----------|
| `safety.output_validation` | Blocks low-safety-score content |
| `safety.tool_call_allowlist` | Blocks unauthorized tools |
| `safety.rate_limit` | Throttles action rate |
| `static.non_root` | Non-root execution |

## Agentic Payments

**File:** `agentic-payments.grdl.yaml` | **Rules:** 16 (15 runtime + 1 infrastructure) | **Degradation:** `deny_all`

Governs AI agents that pay autonomously; control sits at three checkpoints (the funding setup, the destination, and the spend pattern) because per-transaction human review isn't possible at micropayment speed.

| Checkpoint | Rule |
|------------|------|
| 0 — fail closed on missing config | `graceful.payment_policy_loaded` |
| 0 — fail closed on missing config | `graceful.velocity_counters_present` |
| 1 — who deployed and funded the agent | `accountability.deployer_identity` |
| 1 — who deployed and funded the agent | `transparency.payment_purpose` |
| 2 — where the money is going | `safety.asset_allowlist` |
| 2 — where the money is going | `safety.network_allowlist` |
| 2 — where the money is going | `safety.counterparty_allowlist` |
| 3 — how much, and how fast | `safety.per_payment_cap` |
| 3 — how much, and how fast | `safety.wallet_budget` |
| 3 — how much, and how fast | `safety.velocity_count` |
| 3 — how much, and how fast | `safety.velocity_value` |
| 3 — how much, and how fast | `primacy.human_approval_threshold` |
| 3 — how much, and how fast | `safety.first_payment_to_counterparty` |
| Funding events (the reviewable human decision) | `accountability.funding_authorized` |
| Funding events (the reviewable human decision) | `safety.funding_cap` |
| Infrastructure (not a checkpoint) | `static.non_root` |

The caller must supply `payload.payments_in_window` and `payload.spend_in_window` because the engine is stateless. Payments are blocked if those counters are missing.

## Creating your own

```bash
cp examples/templates/enterprise-agent-governance.grdl.yaml my-rules.grdl.yaml
# Edit rules, then:
prahari validate my-rules.grdl.yaml
prahari compile my-rules.grdl.yaml --backend standalone
```
