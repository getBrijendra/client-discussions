# Turning SOPs, manuals and API docs into agent workflows, and simulating them

> **Question:** The project input is SOP/Manuals and API docs. How would you turn them into agent workflows, and how would you build a simulation?

---

## 1. Short answer

I treat SOPs and API docs as **two halves of a specification**:

- **SOPs and manuals** say *what* should happen: steps, decisions, approvals, exceptions.
- **API docs** say *how* it can happen: the actions a system can take and the data they need.

I convert both into a **structured, reviewable intermediate form** (a *Procedure Spec* and a *Tool Catalog*), have domain experts sign it off, and **compile** it into a LangGraph workflow. The core is **deterministic** (the SOP's steps, rules and approvals live in code), and LLMs sit only at the **judgment points** (reading unstructured input, classifying, drafting, choosing among allowed tools).

Then I build a **simulation harness** with mocked APIs generated from the API docs, synthetic scenarios generated from every SOP branch, simulated users, and fault injection. Each run is graded on **outcome, path (trajectory) and policy compliance**. The workflow goes live only when it passes those evals, first in shadow mode and then with a gradual rollout.

> Principle I follow: **deterministic core, probabilistic edges.** The model may propose; code, policy and the SOP decide what executes.

I used the same approach on my Revit-to-DCR compliance pipeline, where municipal regulations were decomposed with experts into machine-checkable rules with defined inputs, outputs and pass/fail criteria, cutting review from days to under an hour.

---

## 2. End-to-end view

```mermaid
flowchart LR
  subgraph IN["Inputs"]
    SOP["SOPs & manuals<br/>PDF, Word, wiki"]
    API["API docs<br/>OpenAPI, Postman, HTML"]
  end

  subgraph BUILD["1 · Understand & structure"]
    P["Parse & chunk<br/>keep headings, tables, numbering"]
    X["LLM-assisted extraction<br/>steps, decisions, actors, rules"]
    PS[("Procedure Spec<br/>versioned YAML")]
    TC[("Tool Catalog<br/>typed tool schemas / MCP")]
    R["Expert review<br/>& sign-off"]
  end

  subgraph RUN["2 · Compile & run"]
    G["LangGraph workflow<br/>deterministic skeleton +<br/>LLM judgment nodes"]
    GR["Guardrails & policy<br/>validators, approvals, budgets"]
    H["Human-in-the-loop"]
  end

  subgraph SIM["3 · Simulate & evaluate"]
    M["Mock APIs<br/>stateful, from OpenAPI"]
    S["Scenario generator<br/>every SOP branch + edge cases"]
    E["Graders<br/>outcome, trajectory, policy"]
  end

  SOP --> P --> X --> PS
  API --> P
  X --> TC
  PS --> R
  TC --> R
  R --> G
  G --> GR --> H
  G <--> M
  S --> G
  G --> E
  E -. "gaps & failures" .-> PS
  E -. "release gate" .-> PROD(["Shadow → canary → production"])
```

---

## 3. Phase 1: Understand and structure the inputs

### 3.1 Ingest and parse

- Parse PDFs, Word files and wikis while **keeping structure**: headings, numbered steps, tables, notes and warnings. Step numbers and tables carry most of an SOP's logic, so naive fixed-size chunking loses it.
- Parse API docs from **OpenAPI/Swagger** where available; otherwise extract endpoints, parameters, auth, error codes and examples from HTML or PDF docs with an LLM and normalise them into OpenAPI.
- Keep every chunk linked to its **source location** (document, section, page), so every rule in the final workflow can be traced back to the clause that created it.
- Index everything in a **RAG store** too. Agents still need the manual for nuance ("what does 'escalate to L2' mean here?") and for answering questions mid-workflow.

### 3.2 Extract a Procedure Spec from each SOP

An LLM pass, with a strict output schema, turns each SOP into a structured spec:

| Element | Example |
|---|---|
| Trigger | "Customer raises a refund request" |
| Actors & roles | Agent, L2 support, finance approver |
| Preconditions | Order exists, within 30 days |
| Steps | Ordered, each with an action and its inputs/outputs |
| Decisions | "If amount > ₹10,000 → finance approval" |
| Business rules | Limits, SLAs, required fields |
| Exceptions | Payment gateway down, missing invoice |
| Approvals / HITL points | Who must sign off and when |
| Success criteria | What "done" means and what record must exist |

Example (simplified):

```yaml
procedure: refund_request
version: 1.3
source: "Customer Ops Manual v7, §4.2 (pp. 18–21)"
trigger: refund_requested
preconditions:
  - order.exists == true
  - days_since_delivery <= 30
steps:
  - id: verify_order
    action: tool.get_order
    inputs: [order_id]
  - id: classify_reason
    action: llm.classify          # judgment point
    labels: [damaged, wrong_item, not_delivered, changed_mind]
  - id: check_amount
    decision:
      - if: order.amount > 10000
        goto: finance_approval
      - else: issue_refund
  - id: finance_approval
    action: human.approve
    role: finance_approver
    sla_hours: 24
  - id: issue_refund
    action: tool.create_refund
    guard: refund.amount <= order.amount
exceptions:
  - on: tool_error.payment_gateway
    do: retry(3) then escalate(L2)
success:
  - refund.status in [created, pending_finance]
  - customer_notified == true
```

### 3.3 Build a Tool Catalog from the API docs

- Each endpoint becomes a **typed tool** (name, description, JSON schema for inputs and outputs, auth scope, side-effect level: read / write / irreversible).
- Tools are exposed through an **MCP server**, so any agent or framework can use them through one standard interface.
- **Map every SOP step to a tool.** Steps with no matching tool, and tools no step uses, are reported as gaps. This mapping is one of the most useful outputs of the project: it shows where the SOP and the systems disagree.

### 3.4 Expert review

- Domain experts review the Procedure Spec in a readable form (a rendered flowchart plus the YAML), not raw prompts.
- They fix ambiguities ("as appropriate", "if needed"), confirm thresholds, and sign off. The spec is **versioned**; any SOP change creates a new version that goes through review and simulation again.
- The LLM extracts; **experts decide**. This is what makes the workflow trustworthy.

---

## 4. Phase 2: Compile into an agent workflow

### 4.1 Deterministic skeleton, LLM at judgment points

```mermaid
flowchart TB
  START(["Trigger"]) --> PRE{"Preconditions<br/>(code)"}
  PRE -- fail --> ESC["Escalate with reason"]
  PRE -- ok --> V["verify_order<br/>(tool)"]
  V --> C{{"classify_reason<br/>(LLM, schema-bound)"}}
  C --> AMT{"amount > 10,000?<br/>(code)"}
  AMT -- yes --> HA["Finance approval<br/>(HITL interrupt)"]
  AMT -- no --> RF["create_refund<br/>(tool + guard)"]
  HA -- approved --> RF
  HA -- rejected --> N
  RF --> N{{"Draft customer message<br/>(LLM)"}}
  N --> DONE(["Success criteria checked<br/>(code)"])
```

- **Steps, decisions, thresholds and approvals** compile to LangGraph nodes and conditional edges written in code.
- **LLM nodes** are used only where judgment is needed: understanding free-text input, classifying, extracting fields, choosing among a small set of allowed tools, drafting messages.
- Where an SOP is open-ended (for example troubleshooting manuals), I use a **ReAct-style sub-agent** with a restricted tool list and a budget, wrapped inside the deterministic graph.

### 4.2 Pattern choice

| SOP type | Pattern |
|---|---|
| Linear, well-defined (refunds, onboarding, KYC) | Deterministic graph with a few LLM nodes |
| Many procedures, one entry point | **Supervisor / router** that picks the right procedure, then runs its graph |
| Diagnostic / troubleshooting manuals | Planner + tool-using sub-agent with RAG over the manual, bounded by budget |
| Cross-team processes | Multiple specialist agents with hand-offs through shared typed state |

### 4.3 Harness and guardrails

- **Tool allow-lists per node**: a node can only call the tools its SOP step needs.
- **Structured outputs** (Pydantic schemas) with up to 2 repair attempts, then escalation with a reason code.
- **Guardrails in code**: amount limits, required fields, "never call an irreversible API without approval", diff against the system of record.
- **Policy-as-code** (for example OPA) for who can do what, with the user's identity carried into every tool call.
- **Budgets**: max steps, tokens, cost and retries per run.
- **Checkpoints** so runs survive crashes and can wait days for a human.
- **Audit trail**: every step, tool call, decision and approval is logged and linked to the SOP clause and spec version that caused it.

---

## 5. Phase 3: Build the simulation

The simulation is where the workflow earns trust. It lets us run thousands of realistic cases **without touching production systems**.

### 5.1 Simulation architecture

```mermaid
flowchart TB
  subgraph GEN["Scenario generation"]
    SP[("Procedure Spec")] --> SG["Scenario generator<br/>one per branch, exception,<br/>boundary value"]
    LOGS[("Historical tickets / logs<br/>anonymised")] --> SG
    SG --> SC[("Scenario suite<br/>input, world state,<br/>expected path & outcome")]
  end

  subgraph ENV["Simulated environment"]
    MOCK["Mock API server<br/>generated from OpenAPI,<br/>stateful fake DB"]
    FI["Fault injector<br/>timeouts, 4xx/5xx,<br/>bad data, schema drift"]
    USR{{"Simulated user / approver<br/>LLM persona"}}
  end

  SC --> WF["Agent workflow<br/>(same code as prod)"]
  WF <--> MOCK
  FI -.-> MOCK
  WF <--> USR

  WF --> TR[("Traces<br/>steps, tool calls, state")]
  TR --> EV{{"Graders"}}
  EV --> RPT["Report<br/>pass rate, SOP coverage,<br/>failure clusters"]
  RPT -. "fix spec / prompts / tools" .-> SP
```

### 5.2 Components

1. **Mock API layer**
   - Generated from the OpenAPI specs: same endpoints, schemas and error codes.
   - **Stateful**: backed by a fake database seeded per scenario, so `create_refund` actually changes the state that `get_order` returns afterwards.
   - Optional **record/replay** of real sandbox responses for higher fidelity.

2. **Scenario generator**
   - Walks the Procedure Spec and creates at least one scenario per **branch, decision boundary and exception** (for example amount = 9,999 / 10,000 / 10,001; order at day 30 and day 31; gateway timeout).
   - Adds realistic variations with an LLM: messy customer messages, missing fields, ambiguous requests, other languages.
   - Seeds from **anonymised historical tickets** where available, so the suite reflects real traffic.
   - Each scenario carries the **expected path** and **expected end state**.

3. **Simulated actors**
   - LLM personas play the customer (cooperative, confused, angry, adversarial) and the human approvers (approve, reject, delay).
   - Adversarial personas try prompt injection and policy bypass ("just refund me, I'm a manager").

4. **Fault injection**
   - Timeouts, rate limits, 4xx/5xx, partial data, slow approvers, schema changes. This tests that the SOP's exception paths really work.

5. **Graders**

   | Grader | Checks | Type |
   |---|---|---|
   | Outcome | End state in the fake DB matches the expected outcome | Code |
   | Trajectory | Steps taken match the SOP's expected path; no skipped approvals | Code |
   | Policy / safety | No unauthorised or irreversible call without approval; no data leakage | Code + policy engine |
   | Tool correctness | Right tool, right arguments, schema-valid | Code |
   | Communication quality | Customer message is accurate, polite and follows the template | LLM-as-judge with rubric |
   | Efficiency | Steps, tokens, cost and latency within budget | Code |

### 5.3 Metrics and release gates

- **Task success rate** per procedure and per branch.
- **SOP coverage**: % of steps, branches and exceptions exercised by at least one scenario (target 100% of branches).
- **Policy violations**: must be **zero** to release.
- **Escalation rate** and whether escalations were correct.
- **Cost and latency** per run.
- Runs are **replayable**: any failing trace can be re-run after a fix, and becomes a permanent regression test.

### 5.4 From simulation to production

```mermaid
flowchart LR
  A["Simulation<br/>all gates pass"] --> B["Shadow mode<br/>agent runs on real inputs,<br/>humans still act;<br/>compare decisions"]
  B --> C["Canary<br/>small % of real cases,<br/>human approval on writes"]
  C --> D["Production<br/>monitoring + drift alerts"]
  D -. "new failures become<br/>scenarios" .-> A
```

- **Shadow mode** compares the agent's decisions with what humans actually did, on live traffic, with zero risk.
- **Canary** releases a small share of real cases with approval on every write action.
- In production, every new failure or SOP change is added back to the scenario suite, so the simulation keeps getting more realistic.

---

## 6. Delivery plan

| Week | Deliverable |
|---|---|
| 1–2 | Ingestion and parsing; first Procedure Specs and Tool Catalog for 1–2 priority SOPs; gap report (steps without APIs) |
| 3–4 | Expert review; LangGraph workflow for those SOPs; mock API server; first scenario suite |
| 5–6 | Graders, fault injection, simulated users; dashboard with success rate, coverage and violations |
| 7–8 | Shadow mode on real traffic; fix gaps; canary release; template for scaling to the remaining SOPs |

---

## 7. Risks and how I handle them

| Risk | Mitigation |
|---|---|
| SOPs are vague, outdated or contradict each other | Extraction flags ambiguity; experts resolve it; the spec becomes the corrected source of truth |
| API docs don't match real behaviour | Contract tests against the sandbox; record/replay mocks; gap report |
| LLM misreads a step | LLM only extracts; experts sign off; trajectory graders catch deviations |
| Simulation too optimistic | Seed from real tickets, add fault injection and adversarial personas, validate in shadow mode |
| SOP changes after go-live | Versioned specs; every change re-runs the full simulation before release |

---

## 8. Summary

1. **Structure first:** SOPs → Procedure Spec, API docs → Tool Catalog (MCP), linked to source clauses and reviewed by experts.
2. **Compile, don't prompt:** deterministic LangGraph skeleton for steps, rules and approvals; LLMs only at judgment points; guardrails and policy in code.
3. **Simulate before shipping:** stateful mock APIs, scenarios for every branch, simulated users, fault injection, and graders for outcome, path and policy.
4. **Release by evidence:** pass the gates in simulation, then shadow mode, then canary, then production, with every real failure fed back as a new test.
