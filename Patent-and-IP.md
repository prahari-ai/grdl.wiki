# Patent and IP

GRDL is open-source software (Apache 2.0). The underlying governance framework is covered by patent filings that protect the original innovations. This page clarifies the relationship.

## What is open source (Apache 2.0)

Everything in the repository under `cmd/`, `internal/`, `examples/`, and `core/sandbox/`:

- **GRDL schema** — the Go type definitions for rules, rulesets, conditions, remedies
- **GRDL loader** — YAML parsing into typed structures
- **GRDL compiler** — three-pass compilation into OpenShell YAML and CFAIS runtime config
- **CFAIS engine** — deterministic rule evaluator with graceful degradation
- **HTTP sidecar** — the server that runs inside OpenShell sandboxes
- **CLI** — compile, validate, evaluate, serve commands
- **Governance templates** — enterprise, DAO, AI safety rulesets
- **OpenShell sandbox** — Dockerfile, policy.yaml, README for community contribution

You can use, modify, fork, and distribute all of the above under Apache 2.0 terms.

## What is source-available (BSL 1.1)

The `enterprise/` directory (currently placeholder, modules not yet released):

- **RITAM** — multi-law mathematical integrity checking (Benford's Law, Zipf distribution, Shannon entropy analysis for fraud detection)
- **KLK.AI full auditor** — complete seven-module constitutional auditing system with Nash equilibrium verification
- **Lean 4 bridge** — formal verification proof integration for runtime assertion checking

BSL 1.1 terms: source always visible, free for non-production use, free for up to 10 agents in production, commercial license above that. Each version converts to Apache 2.0 four years after release.

## Patent filings

The following Indian patent filings cover the underlying innovations. The patents protect the concepts; the open-source code is a licensed implementation.

| Patent | Filing number | What it covers |
|--------|--------------|----------------|
| **GRDL** | 202641000868 | Governance Rule Definition Language — structured encoding of governance rules for autonomous systems, compilation into machine-enforceable policies |
| **CFAIS** | 202641001109 | Constitutional Framework for Autonomous Intelligent Systems — Seven Governance Laws, deterministic evaluation architecture, graceful degradation |
| **RITAM** | IN202541121436 | Multi-law mathematical integrity verification — applying Benford's Law, Zipf distribution, and entropy analysis to detect manipulation patterns |
| **MLSC** | IN202541113541 | Multi-Layer Stakeholder Cooperative governance — cryptographic approval voting, zero-knowledge proofs, homomorphic tallying |
| **MLSC (Sahmati)** | IN202541129884 | Extended cooperative governance with bounded liquid democracy |

Additional filings cover domain-specific implementations (CBDC taxation, supply chain orchestration, cooperative finance) that are not part of this repository.

## What the patents mean for users

**Using GRDL to govern your agents:** Fully permitted under Apache 2.0. No patent license required. The open-source license grant includes patent rights for the code as distributed.

**Writing GRDL templates for your jurisdiction or industry:** Fully permitted. Your rules are your IP.

**Forking and modifying the engine:** Fully permitted under Apache 2.0.

**Building a competing governance product using the patented concepts:** This is where patent protection applies. The patents cover the architectural innovations (compiling governance rules into infrastructure enforcement policies, the Seven Laws framework, deterministic constitutional evaluation). A clean-room reimplementation of these concepts without a license from the patent holder would require legal analysis.

## Formal verification

Nine governance theorems have been formally verified in Lean 4 via the Goedel-Prover:

- DSIC (Dominant Strategy Incentive Compatibility)
- Nash Equilibrium stability for cooperative governance
- Arrow's Impossibility Theorem bypass via approval voting
- Multi-layer veto properties
- Additional properties covering fairness and manipulation resistance

The Lean 4 proof source code is not part of this repository. Theorem statements and proof sketches are published in the DAWO26 conference paper.

When a GRDL rule cites `formal_proof: "lean4:MLSC.DSIC_theorem"`, this indicates that the rule's logical structure corresponds to a formally verified governance property. The Lean 4 bridge (enterprise module, future release) will provide runtime verification that the rule's conditions correctly implement the proven theorem.
