# CFAIS Engine Architecture

CFAIS (Constitutional Framework for Autonomous Intelligent Systems) is the runtime evaluation engine inside GRDL. This page explains how it works internally.

## Design principles

**Deterministic.** Every evaluation is a traversal of a condition tree using mathematical comparisons and set operations. Same input produces the same output, every time. No ML inference, no probabilistic evaluation, no randomness.

**Stateless between evaluations.** The engine holds no mutable state between requests. All state lives in the `EvaluationContext` passed with each request. This makes the engine safe for concurrent use — Go's goroutines handle parallel requests without locks.

**First-match-deny.** Rules are evaluated in order. The first rule whose condition matches and whose severity is `critical` or `high` produces a `deny` verdict and stops evaluation. If no rules trigger, the action is allowed. This is the same semantics as firewall rules — predictable and easy to reason about.

**Fail-safe.** If anything goes wrong during evaluation (type mismatch, nil pointer, malformed condition), the engine applies the configured graceful degradation policy rather than crashing or silently allowing.

## Evaluation flow

```
EvaluationContext arrives
         │
         ▼
  ┌─ Scope lookup ─┐
  │                 │
  │  scope index    │ ── rules matching ctx.ActionType
  │  wildcard rules │ ── rules with scope "*"
  │                 │
  └────────┬────────┘
           │
           ▼ (for each rule in order)
    ┌──────────────┐
    │  Enforcement  │ ── skip if "shadow"
    │  check        │
    └──────┬───────┘
           │
           ▼
    ┌──────────────┐
    │  Condition    │ ── evaluate condition tree
    │  evaluation   │    (recursive, deterministic)
    └──────┬───────┘
           │
       match? ── no ──▶ next rule
           │
          yes
           │
           ▼
    ┌──────────────┐
    │  Severity     │
    │  check        │
    └──────┬───────┘
           │
    critical/high ──▶ DENY (stop, return verdict with explanation)
    medium        ──▶ ALLOW_WITH_AUDIT (stop)
    low/advisory  ──▶ continue to next rule
           │
           ▼
    (all rules checked, none triggered)
           │
           ▼
        ALLOW
```

## Scope indexing

On initialization, the engine builds two data structures:

- `scopeIndex` — a map from action type string to a slice of rules that declare that scope
- `wildcardRules` — a slice of rules with scope `"*"`

When evaluating, the engine concatenates the scope-specific rules with the wildcard rules. Scope-specific rules are evaluated first, giving them priority.

```go
applicable := scopeIndex[ctx.ActionType] + wildcardRules
```

This avoids iterating all rules for every evaluation. With 100 rules across 20 scopes, a typical evaluation only checks 5-10 rules instead of 100.

## Condition evaluation

Conditions form a tree. Leaf nodes are atomic comparisons. Internal nodes are logical combinators.

### Atomic evaluation

```go
actual := resolveField(condition.Field, ctx)    // e.g., payload.amount → 5000
expected := condition.Value                       // e.g., 1000
// or if ValueSource is set:
expected = resolveField(condition.ValueSource, ctx)  // e.g., context.budget → 1000

switch condition.Operator {
case "gt":  return actual > expected
case "lt":  return actual < expected
case "eq":  return actual == expected
case "in":  return actual in expected
// ... etc
}
```

Type coercion is defensive — the engine attempts `float64` conversion for numeric operators and falls back to string comparison. Type mismatches produce `false` (condition not met), never panics.

### Composite evaluation

```go
switch node.Logic {
case "all_of":  // AND — all children must match
case "any_of":  // OR — at least one child must match
case "none_of": // NOT — no children may match
}
```

Composite conditions nest arbitrarily. Evaluation is recursive with short-circuit logic — `all_of` stops at the first `false`, `any_of` stops at the first `true`.

## Field resolution

The `resolveField` function maps dotted paths to values in the evaluation context:

```
"payload.transaction.amount"  →  ctx.Payload["transaction"]["amount"]
"context.remaining_budget"    →  ctx.Context["remaining_budget"]
"agent_id"                    →  ctx.AgentID
"action_type"                 →  ctx.ActionType
"config.X"                    →  engine config map
```

Nested maps are traversed by splitting on `.` and walking the tree. Missing keys return `nil`, which causes the condition to evaluate as `false` (not met) rather than erroring.

## Verdict construction

When a rule matches, the engine constructs an `EvaluationResult` containing:

- `Verdict` — allow, deny, allow_with_audit, modify, or escalate
- `RuleID` and `RuleName` — which rule triggered
- `LawsInvoked` — which governance laws this rule enforces
- `PolicyRefsCited` — which governance document provisions are cited
- `Explanation` — human-readable explanation (Law 2: Transparency)
- `RemedyAction`, `RemedyMessage`, `Alternative` — what to do about it
- `EvalTimeUs` — evaluation time in microseconds
- `FormallyVerified` and `FormalProof` — whether this rule has a Lean 4 proof

## Performance characteristics

| Metric | Value |
|--------|-------|
| Single evaluation latency | < 1 microsecond |
| Memory per engine instance | ~3 MB |
| Binary size | ~6.5 MB (statically compiled) |
| Startup time | < 20 ms |
| Concurrency model | Goroutines (no GIL, no locks) |
| Rule capacity | Tested to 1000 rules, O(n) worst case per scope |

The engine is CPU-bound on condition evaluation. There is no I/O, no network calls, no disk access during evaluation. All rule data is loaded into memory at startup.
