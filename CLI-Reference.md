# CLI Reference

## prahari compile

Compiles a GRDL ruleset into enforcement config for the specified backend.

```bash
prahari compile <ruleset.grdl.yaml> [--backend openshell|docker|standalone] [--output-dir <dir>]
```

Default backend: `openshell`. Default output: `./compiled/`.

Produces two files:
- `<backend>-policy.yaml` — infrastructure config for the selected backend
- `cfais-runtime.yaml` — CFAIS sidecar config (identical across backends)

## prahari validate

```bash
prahari validate <ruleset.grdl.yaml>
```

Checks syntax, required fields, enum values. Exit 0 on success, 1 on failure.

## prahari evaluate

```bash
prahari evaluate <ruleset.grdl.yaml> <action.json>
```

Evaluates a single action. Uses standalone backend internally. Outputs JSON verdict.

## prahari serve

```bash
prahari serve <ruleset.grdl.yaml> [--addr :9700]
```

Starts the CFAIS sidecar HTTP server. See [[Sidecar API Reference]] for endpoints.

## prahari version

```bash
prahari version
# prahari 0.2.0
```
