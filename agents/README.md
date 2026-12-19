# Agents

> **One front door.** You talk to your Chief of Staff; it hands work to the right specialist and brings back drafts for your yes.

```mermaid
flowchart TB
  Y["you · request"] --> C["chief of staff<br/>front door"]
  C --> S1["content<br/>e.g. Copywriter, Designer"]
  C --> S2["sales<br/>e.g. Speed to Lead, Proposal Writer"]
  C --> S3["admin<br/>e.g. Executive Assistant, Bookkeeper"]
  S1 --> R["drafts back to<br/>chief of staff"]
  S2 --> R
  S3 --> R
  R --> OK["you · approve"]
```

## Roster

Start with one agent. Add a specialist only when a job keeps coming back.

| Agent | Owns | Status |
|---|---|---|
| [Chief of Staff](chief-of-staff/README.md) | Your front door: daily list, routing, follow-ups, drafts for approval | Live |
| Example: Copywriter | Posts and emails in my voice | Testing |

## Adding an agent

1. Pick one from the AI Library (each agent comes as its own zip), or copy [`_template/`](_template/README.md) to make your own.
2. Put it in its own folder here, for example `agents/copywriter/`.
3. Add a row to the roster above, to [`team.md`](../business-context/team.md) and to the [workflow register](../business-context/workflow-register.md).

## Rules for every agent

- Load [`business-context/`](../business-context/) first.
- Follow the "Ask me first" rules in [`AGENTS.md`](../AGENTS.md): draft freely, act only with a yes.
- One owner per job. No two agents own the same workflow.
