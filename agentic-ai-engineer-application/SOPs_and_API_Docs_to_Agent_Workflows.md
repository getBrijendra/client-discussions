# From SOPs and API Docs to Agent Workflows

SOPs and manuals describe **what** should happen. API docs describe **how** it can happen. Together they form one specification. The approach turns them into agent workflows in three stages: **structure**, **compile**, and **simulate**.

> **Principle:** deterministic core, probabilistic edges. The model proposes; code, policy and the SOP decide what actually runs.

```mermaid
flowchart LR
  SOP["SOPs & manuals"] --> S1
  API["API docs"] --> S1
  S1["1 · Structure<br/>Procedure Specs + Tool Catalog<br/>expert sign-off"] --> S2["2 · Compile<br/>LangGraph workflows<br/>with guardrails"]
  S2 --> S3["3 · Simulate<br/>mock APIs, scenarios,<br/>graders"]
  S3 -- "gates pass" --> PROD(["Shadow → canary → production"])
  S3 -. "gaps & failures" .-> S1
```

---

## 1. Structure the inputs

```mermaid
flowchart LR
  A["SOPs & manuals<br/>PDF, Word, wiki"] --> P["Parse with structure<br/>headings, steps, tables"]
  B["API docs<br/>OpenAPI, HTML"] --> P
  P --> X{{"LLM-assisted extraction<br/>strict schema"}}
  X --> PS[("Procedure Spec<br/>per SOP, versioned")]
  X --> TC[("Tool Catalog<br/>typed tools via MCP")]
  PS --> MAP["Map steps ↔ tools<br/>report gaps"]
  TC --> MAP
  MAP --> R["Expert review<br/>& sign-off"]
```

- **Procedure Spec.** Each SOP becomes a structured spec covering trigger, actors, preconditions, steps, decisions, business rules, exceptions, approvals and success criteria. Every rule links back to the clause it came from.
- **Tool Catalog.** Each API endpoint becomes a typed tool, served through an MCP server and tagged as *read*, *write* or *irreversible*.
- **Gap report.** Every SOP step is mapped to a tool. Steps with no API, and APIs with no step, show where the process and the systems disagree.
- **Expert sign-off.** The LLM extracts; domain experts confirm thresholds, resolve vague wording and approve each version.

---

## 2. Compile into agent workflows

Each procedure becomes a LangGraph workflow. Steps, thresholds and approvals are fixed in code. LLMs are used only where judgment is needed.

```mermaid
flowchart TB
  T(["Trigger"]) --> RT{{"Router<br/>picks the procedure"}}
  RT --> PRE{"Preconditions<br/>(code)"}
  PRE -- fail --> ESC["Escalate with reason"]
  PRE -- ok --> J{{"Judgment node (LLM)<br/>read, classify, extract"}}
  J --> D{"Business rule<br/>(code)"}
  D -- "needs approval" --> H["Human approval"]
  D -- ok --> ACT["Tool call<br/>(guarded)"]
  H --> ACT
  ACT --> MSG{{"Draft response (LLM)"}}
  MSG --> OK(["Success criteria<br/>checked in code"])
```

| SOP type | Workflow pattern |
|---|---|
| Linear and well defined (refunds, onboarding, KYC) | Fixed graph with a few LLM nodes |
| Many procedures, one entry point | Router that picks the right procedure graph |
| Troubleshooting manuals | Tool-using sub-agent with RAG over the manual and a fixed budget |
| Cross-team processes | Specialist agents handing off through shared state |

**Controls around the model**
- Each node can call only the tools its step needs.
- Outputs are validated against a schema and repaired or escalated.
- Guardrails and access policy are enforced in code, with the user's identity on every call.
- Runs have budgets for steps, tokens and cost, plus checkpoints to resume.
- Irreversible actions need human approval.
- Every step is logged and traced back to the SOP version that caused it.

---

## 3. Simulate before production

The simulation runs thousands of realistic cases against the same workflow code, without touching real systems.

```mermaid
flowchart TB
  PS[("Procedure Spec")] --> SG["Scenario generator<br/>every branch, boundary,<br/>exception"]
  HIST[("Anonymised<br/>real cases")] --> SG
  SG --> WF["Agent workflow<br/>(production code)"]
  WF <--> MOCK["Mock APIs<br/>from OpenAPI, stateful"]
  WF <--> PER{{"Simulated users<br/>& approvers"}}
  FI["Fault injection<br/>timeouts, errors, bad data"] -.-> MOCK
  WF --> GR{{"Graders"}}
  GR --> REP["Report<br/>success, coverage,<br/>violations"]
  REP -. "fixes" .-> PS
```

- **Mock APIs** generated from the OpenAPI specs keep state, so a write changes what later reads return.
- **Scenarios** cover every branch, decision boundary and exception, plus messy real-world variations. Each scenario records the expected path and end state.
- **Simulated people** are LLM personas for customers and approvers, including adversarial ones that try to bypass policy.
- **Fault injection** tests the SOP's exception paths with timeouts, error responses, partial data and schema changes.

| Grader | What it checks |
|---|---|
| Outcome | Final system state matches the expected result |
| Trajectory | The SOP path was followed and no approval was skipped |
| Policy | No unauthorised or irreversible action |
| Tool use | Right tool with valid arguments |
| Message quality | Accurate, clear response (LLM judge with rubric) |
| Efficiency | Steps, cost and latency within budget |

---

## 4. From simulation to production

```mermaid
flowchart LR
  A["Simulation<br/>all gates pass"] --> B["Shadow mode<br/>agent decides, humans act;<br/>compare"]
  B --> C["Canary<br/>small share of real cases"]
  C --> D["Production<br/>monitoring & drift alerts"]
  D -. "new failures become test cases" .-> A
```

**Release gates:** a high task success rate, every SOP branch tested, and **zero** policy violations. When an SOP changes, its spec is versioned and the full simulation runs again before release.

---

## Proven approach

The same method powered a **Revit-to-DCR compliance pipeline**. With domain experts, municipal building regulations were turned into rules a machine can check, each traced to its clause, and compliance review fell from days to under an hour.
