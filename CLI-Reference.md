# CLI Reference

The `prahari` binary provides four commands.

## prahari validate

Validates a GRDL ruleset file for syntax and structural correctness.

```bash
prahari validate <ruleset.grdl.yaml>
```

Checks: valid YAML, required fields present, known enum values for severity/enforcement/target, condition structure.

Exit code 0 on success, 1 on failure with error description.

## prahari compile

Compiles a GRDL ruleset into OpenShell policy YAML and CFAIS runtime configuration.

```bash
prahari compile <ruleset.grdl.yaml> [--output-dir <dir>]
```

Default output directory: `./compiled/`

Produces:
- `openshell-policy.yaml` — OpenShell schema v1, merge into sandbox policy
- `cfais-runtime.yaml` — CFAIS sidecar configuration

Prints compilation statistics: total rules, static/dynamic/runtime split, laws covered, warnings.

## prahari evaluate

Evaluates a single action (JSON file) against a compiled ruleset. Useful for testing rules before deployment.

```bash
prahari evaluate <ruleset.grdl.yaml> <action.json>
```

The action JSON must contain:

```json
{
  "action_id": "string",
  "action_type": "string",
  "agent_id": "string",
  "payload": {},
  "context": {}
}
```

Output is JSON with verdict, rule ID, laws invoked, explanation, and evaluation time.

## prahari serve

Starts the CFAIS sidecar HTTP server.

```bash
prahari serve <ruleset.grdl.yaml> [--addr :9700]
```

Default address: `:9700`

The server loads and compiles the ruleset on startup, then accepts evaluation requests via HTTP.

## prahari version

Prints the version string.

```bash
prahari version
# prahari 0.1.0
```
