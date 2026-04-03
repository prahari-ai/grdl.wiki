# Agent Integration Guide

GRDL governs any autonomous AI agent through the CFAIS sidecar HTTP API. This page shows how to connect specific agent frameworks.

## Architecture (all frameworks)

```
Agent framework decides to call a tool/function
    |
    v
Your integration code calls POST http://localhost:9700/evaluate
    |
    v
CFAIS sidecar evaluates → returns verdict (allow/deny)
    |
    +-- allow → execute the tool call
    +-- deny  → skip, log the explanation, adjust plan
```

Start the sidecar:

```bash
prahari serve your-rules.grdl.yaml --addr :9700
```

## Gemma 4 + Ollama

Gemma 4 has native function calling. Each function call is a structured JSON decision — exactly what GRDL evaluates.

```python
import requests
import ollama

def governed_tool_call(tool_name, tool_args, agent_id="gemma4-local"):
    """Wrap every Gemma 4 function call with GRDL governance."""
    verdict = requests.post("http://localhost:9700/evaluate", json={
        "action_id": f"{agent_id}-{tool_name}",
        "action_type": "tool_invocation",
        "agent_id": agent_id,
        "payload": {
            "tool_name": tool_name,
            "on_behalf_of": "user",
            **tool_args
        },
        "context": {
            "allowed_tools": ["search", "calculator", "read_file"],
            "remaining_budget": 1000,
        }
    }).json()

    if verdict["verdict"] == "deny":
        return {"error": verdict["explanation"]}

    # Proceed with actual tool execution
    return execute_tool(tool_name, tool_args)
```

Use the `ai-safety` template for tool allowlists and rate limiting, or `enterprise-agent-governance` for budget and privilege controls.

## OpenClaw

OpenClaw agents running locally on RTX PCs can route tool calls through the GRDL sidecar. The sidecar runs alongside OpenClaw — no OpenShell required.

Start both processes:

```bash
# Terminal 1: GRDL governance sidecar
prahari serve enterprise-rules.grdl.yaml --addr :9700

# Terminal 2: OpenClaw agent
openclaw tui
```

For OpenClaw inside NemoClaw/OpenShell, use the `openshell` backend instead — OpenShell's network policy routes traffic through the sidecar automatically.

## LangChain / LangGraph

Add GRDL as a tool-call interceptor:

```python
import requests

def grdl_check(action_type: str, payload: dict, context: dict) -> dict:
    return requests.post("http://localhost:9700/evaluate", json={
        "action_id": "langchain-action",
        "action_type": action_type,
        "agent_id": "langchain-agent",
        "payload": payload,
        "context": context,
    }).json()

# In your agent's tool-calling loop:
verdict = grdl_check("financial_transaction", {"amount": 50000}, {"auto_approval_limit": 10000})
if verdict["verdict"] == "deny":
    # Agent receives the denial reason and adjusts
    pass
```

## CrewAI / AutoGen / custom agents

The pattern is identical for any framework. Before executing any action:

1. POST the action details to `http://localhost:9700/evaluate`
2. If verdict is `allow` — proceed
3. If verdict is `deny` — pass the `explanation` and `alternative` back to the agent so it can adjust its plan

The sidecar is a standard HTTP server. Any language, any framework, 10 lines of integration code.

## Performance impact

The sidecar adds <1 microsecond of evaluation latency per action. HTTP round-trip on localhost adds ~0.1-0.5ms. Total governance overhead: <1ms per agent action. This is negligible compared to LLM inference time (100ms-10s per generation).
