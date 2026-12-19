# Workflow: Name

```mermaid
flowchart LR
  A["trigger"] --> B["step"]
  B --> C["step"]
  C --> D["you approve"]
```

| Field | Detail |
|---|---|
| **Workflow name** | |
| **Owner agent** | |
| **Business outcome** | What this saves or makes, in one line |
| **Trigger** | What starts it: a time, a message, a new file |
| **Inputs** | What it needs, and which context files to read |
| **Steps** | 1. · 2. · 3. |
| **Decisions and rules** | |
| **Tools** | |
| **Human approval** | What needs your yes, and where you give it |
| **Exceptions** | Cases the workflow doesn't cover |
| **If it fails** | What the agent does when it gets stuck |
| **Test input** | A safe sample to try it on |
| **Expected result** | What good looks like for that sample |
| **Success metric** | |
| **Baseline** | How long or how well it went before AI |
| **Version** | 0.1 |
| **Last reviewed** | |
