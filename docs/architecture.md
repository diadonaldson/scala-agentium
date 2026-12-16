# Architecture

Agent Control Plane has three layers:

1. **Registry** — the source of truth for every agent: owner, purpose, model, tools, permissions, budget.
2. **Telemetry** — cost, latency, eval scores, and audit events streamed from each agent.
3. **Control** — kill switches, approval gates, and budget enforcement applied back to agents.

Agents report in through a small SDK or webhook. The dashboard never sits in the request path, so governance adds no latency to production work.
