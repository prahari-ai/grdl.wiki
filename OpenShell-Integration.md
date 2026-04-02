# OpenShell Integration

GRDL integrates with NVIDIA OpenShell as a governance sidecar that runs inside the sandbox. This page explains how the integration works, what gets compiled, and how to deploy.

## Architecture

```
┌─────────────────────────── OpenShell Sandbox ───────────────────────────┐
│                                                                         │
│   Agent (OpenClaw / Claude Code / Codex / custom)                       │
│       │                                                                 │
│       │  HTTP request to external API                                   │
│       ▼                                                                 │
│   OpenShell Gateway                                                     │
│       │                                                                 │
│       │  network_policy routes to cfais_sidecar                         │
│       ▼                                                                 │
│   CFAIS Sidecar (:9700)                                                 │
│       │                                                                 │
│       │  evaluate(action) → verdict                                     │
│       │                                                                 │
│       ├── ALLOW → Gateway forwards request to target                    │
│       └── DENY  → Gateway returns 403 with explanation                  │
│                                                                         │
│   /sandbox/cfais-rules/   (read-only to agent)                          │
│   /sandbox/cfais-audit/   (append-only audit log)                       │
└─────────────────────────────────────────────────────────────────────────┘
```

The agent never communicates directly with the sidecar. OpenShell's network policy layer handles the routing transparently. The agent makes a normal HTTP request; OpenShell intercepts it and checks governance compliance before forwarding.

## What the compiler produces

When you run `prahari compile`, the GRDL compiler produces two files:

### openshell-policy.yaml

This is a valid OpenShell policy schema v1 document. It merges directly into any sandbox configuration.

```yaml
version: 1
filesystem_policy:
  include_workdir: true
  read_only:
    - /usr
    - /lib
    - /proc
    - /dev/urandom
    - /etc
    - /sandbox/cfais-rules      # agent cannot modify governance rules
  read_write:
    - /sandbox
    - /tmp
    - /dev/null
    - /sandbox/cfais-audit      # audit logs written by sidecar
process:
  run_as_user: sandbox
  run_as_group: sandbox
landlock:
  compatibility: best_effort
network_policies:
  cfais_sidecar:
    name: cfais-governance-engine
    endpoints:
      - host: 127.0.0.1
        port: 9700
        protocol: rest
        tls: passthrough
        enforcement: enforce
        access: full
    binaries:
      - path: /sandbox/**
```

Key governance decisions enforced at the OpenShell level:

- `/sandbox/cfais-rules` is read-only — the agent cannot modify its own governance rules (Law 1: Primacy)
- The process runs as `sandbox` user, never root (Law 5: Safety)
- The CFAIS sidecar is reachable via network policy with full REST access
- All agent binaries route through the sidecar

### cfais-runtime.yaml

This configures the CFAIS sidecar engine — which rules to load, which laws are active, graceful degradation settings, and audit configuration. The sidecar reads this on startup.

## Deployment options

### Option 1: Community sandbox (one command)

```bash
openshell sandbox create --from prahari-constitutional
```

This pulls the pre-built Docker image with the `prahari` binary, default enterprise governance template, and the OpenShell policy.yaml pre-configured.

### Option 2: Custom Docker build

```bash
git clone https://github.com/prahari-ai/grdl.git
cd grdl

# Edit examples/templates/ to customize rules, or write your own .grdl.yaml

docker build -t prahari-cfais:0.1.0 -f core/sandbox/Dockerfile .
docker run -p 9700:9700 prahari-cfais:0.1.0
```

The multi-stage Dockerfile produces a ~15MB image (Alpine base + 6.5MB Go binary).

### Option 3: Manual integration with existing sandbox

If you already have an OpenShell sandbox running:

1. Compile your ruleset: `prahari compile my-rules.grdl.yaml`
2. Copy the compiled `openshell-policy.yaml` and merge its contents into your sandbox's existing policy
3. Copy the `prahari` binary into your sandbox image
4. Add the sidecar to your Dockerfile's entrypoint or run it as a background process
5. Apply the updated policy: `openshell policy set <sandbox> --file policy.yaml`

## Out-of-process enforcement

A critical property: governance rules live outside the agent's control. The agent cannot:

- Read or modify the GRDL rules (filesystem policy: read-only)
- Bypass the sidecar (network policy: all traffic routes through it)
- Run as root (process policy: non-root enforcement)
- Tamper with audit logs (sidecar writes to append-only path)

This is the "out-of-process enforcement" architecture that Futurum Group identified as the key standard enterprises should demand. The governance layer is not inside the agent's prompt or system message — it's in the infrastructure surrounding the agent.

## Compatibility

GRDL compiles to OpenShell policy schema version 1, which is the current schema as of the OpenShell early preview release (March 2026). The compiled YAML uses only standard OpenShell features: filesystem_policy, network_policies, process, and landlock. No custom extensions or patches required.

The sidecar is a standard HTTP server. It works with any agent that runs inside OpenShell — OpenClaw, Claude Code, Codex, OpenCode, or custom agents.
