# Scala Agentium

**Govern every AI agent in your company from one place.**

Scala Agentium is an open-source dashboard for teams adopting AI agents faster than they can track them. Register every agent, see what each one costs, audit every decision it makes, score it with evals, and shut it down instantly when it misbehaves.

Built by [Dia Donaldson](https://ddonaldson.netlify.app), Continuous Improvement Specialist.

## Why

Companies are deploying agents the way they once deployed spreadsheets: everywhere, undocumented, and impossible to audit. IT Operations ends up owning the risk without owning the visibility. Scala Agentium gives operations teams the same rigor for agents that they already apply to systems and infrastructure.

## Features

- **Agent registry** — every agent, its owner, purpose, model, tools, and permissions in one inventory
- **Cost visibility** — spend per agent, per team, per model, with budget alerts before the bill surprises you
- **Audit trails** — every action an agent takes, logged with inputs, outputs, and approvals
- **Eval scores** — quality tracked over time so regressions show up before users do
- **Kill switches** — pause or disable any agent instantly, with the reason recorded
- **Human approval gates** — route high-risk actions to a person before they execute

## Quick start

```bash
git clone https://github.com/diadonaldson/scala-agentium.git
cd scala-agentium
# open the demo dashboard
open index.html
```

## Roadmap

- [ ] Live telemetry ingestion (OpenTelemetry)
- [ ] Per-agent budget enforcement
- [ ] Eval harness with golden datasets
- [ ] Slack and email approval gates
- [ ] Role-based access control

## License

MIT
