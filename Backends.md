# Backends

GRDL rules compile into any enforcement backend. The compiler separates rules into three categories and delegates infrastructure output to the selected backend.

## Rule targets (runtime-agnostic)

| Target | What it governs | OpenShell | Docker | Standalone |
|--------|----------------|-----------|--------|------------|
| `infrastructure` | Filesystem, process, kernel-level | filesystem_policy + landlock + process | seccomp + mount policy | Advisory only |
| `network` | Network endpoint control | network_policies with REST inspection | nftables rules | Advisory only |
| `runtime` | Semantic decisions per request | CFAIS sidecar | CFAIS sidecar | CFAIS sidecar |
| `hybrid` | Network + runtime combined | Both | Both | Advisory + sidecar |

The CFAIS sidecar (the `prahari serve` binary) works identically in all backends. Only the infrastructure enforcement layer changes.

## OpenShell backend

```bash
prahari compile rules.grdl.yaml --backend openshell
```

Produces `openshell-policy.yaml` — valid OpenShell schema v1. Merges directly into any NemoClaw sandbox configuration.

Infrastructure enforcement: Landlock LSM (kernel-level filesystem isolation), seccomp (syscall filtering), network namespaces with REST protocol inspection.

Use when: deploying agents inside NVIDIA NemoClaw / OpenShell sandboxes.

## Docker backend

```bash
prahari compile rules.grdl.yaml --backend docker
```

Produces `docker-policy.yaml` containing a Docker Compose service definition for the CFAIS sidecar and a seccomp profile for the agent container.

Infrastructure enforcement: seccomp profiles block dangerous syscalls, read-only filesystem mounts protect governance rules, non-root user enforcement.

Use when: deploying agents in standard Docker containers without NVIDIA dependencies.

## Standalone backend

```bash
prahari compile rules.grdl.yaml --backend standalone
```

Produces `standalone-policy.yaml` — advisory only. No infrastructure enforcement. The CFAIS sidecar runs as a standalone HTTP server, and the agent application calls it voluntarily before each action.

This is Approach 1: the agent framework is responsible for respecting the verdict. The sidecar evaluates deterministically and returns allow/deny with a full explanation.

Use when: integrating GRDL into existing agent frameworks (Gemma 4 + Ollama, LangChain, OpenClaw on bare metal, custom agents). See [[Agent Integration Guide]] for framework-specific examples.

### Planned: built-in runtime (Approach 2)

A future `grdl-runtime` binary will provide Linux namespace isolation + nftables + seccomp configured directly from GRDL rules, without requiring OpenShell or Docker. This will make GRDL a fully self-contained governance + enforcement solution.

## Legacy target values

GRDL v0.1.0 used OpenShell-specific target names. These are still accepted and automatically normalized:

| Legacy value | Normalized to |
|-------------|---------------|
| `openshell_static` | `infrastructure` |
| `openshell_dynamic` | `network` |
