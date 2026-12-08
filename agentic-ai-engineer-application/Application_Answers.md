# Application answers (copy-ready)

Short versions to paste into the application form. Full write-ups with diagrams:
- [Shipped_LLM_Agent_Product.md](Shipped_LLM_Agent_Product.md)
- [SOPs_and_API_Docs_to_Agent_Workflows.md](SOPs_and_API_Docs_to_Agent_Workflows.md)

---

## Please share a link and explain an LLM or agent product you shipped. What was the architecture (models, agent framework, tool use, RAG)?

**Product:** Sociali.ai, https://sociali.ai (case study: https://brij.neuralarch.workers.dev/work/brandsocial-content-platform/)
**Role:** CTO, hands-on in the AI features (2024–2025)

Sociali.ai is an AI social media management platform. A brand connects its accounts once and the system understands the brand, plans content, generates posts and short videos, checks them, and publishes to Facebook, Instagram, LinkedIn, Threads and Google My Business after the brand team approves.

**Architecture**
- **Agent framework:** LangGraph. A supervisor/router reads the trigger (new brand, new planning period, upcoming local event, user edit) and runs only the agents that request needs. Specialist agents (brand understanding, content plan, copy, visual/template, video, platform adapter) share one typed state, with conditional edges, retry loops and checkpoints.
- **Models:** OpenAI and Google Gemini behind one model gateway. OpenAI handles planning, structured outputs and copy. Gemini handles long brand documents, multimodal checks and search-grounded answers. Web search runs through both providers' grounded search.
- **RAG:** Brand guidelines (tone, palette, logo rules, do's and don'ts, past posts) are chunked by section, embedded and filtered per brand, so every post stays on-brand and tenants stay isolated. A structured brand profile is also extracted for rule checks in code.
- **Tools and MCP:** MCP servers fetch public holidays, festivals and local events for the brand's country and city, so the plan includes timely local posts. Other tools: web search, a template engine for branded visuals, a video composition pipeline, and the social platform APIs for publishing.
- **Quality and safety:** Graders score every post for brand fit, tone, accuracy, platform rules and safety. Failing posts go back to the right agent with the reason. Nothing is published without human approval (a LangGraph interrupt), and every step is traced.

**Results:** weekly content output up 6× with the same team, and branded video turnaround cut from days to under 20 minutes.

---

## The project input is SOP/Manuals and API docs. How would you turn them into agent workflows, and how would you build a simulation?

I treat SOPs and API docs as two halves of one specification: SOPs say *what* should happen, and API docs say *how* it can happen. My principle is a deterministic core with probabilistic edges: the model may propose, but code, policy and the SOP decide what executes.

**1. Structure the inputs**
- Parse SOPs and manuals while keeping headings, numbered steps and tables. Use an LLM with a strict schema to extract a versioned **Procedure Spec** for each SOP: trigger, actors, preconditions, steps, decisions, business rules, exceptions, approvals and success criteria. Every rule links back to its source clause.
- Turn API docs (OpenAPI where available) into a **Tool Catalog** of typed tools exposed through an MCP server, each tagged read, write or irreversible. Map every SOP step to a tool and report gaps both ways.
- Domain experts review and sign off the spec. The LLM extracts; experts decide.

**2. Compile into agent workflows**
- Build each procedure as a LangGraph graph. Steps, thresholds and approvals are nodes and conditional edges in code. LLM nodes are used only for judgment: reading free text, classifying, extracting fields, choosing among allowed tools, drafting messages.
- A router picks the right procedure when there are many. Open-ended troubleshooting manuals get a bounded tool-using sub-agent with RAG over the manual.
- The harness adds tool allow-lists per node, schema-validated outputs with repair, guardrails in code, policy-as-code with the user's identity, budgets, checkpoints, human-in-the-loop on risky actions, and a full audit trail.

**3. Build the simulation**
- **Mock APIs** generated from the OpenAPI specs, backed by a stateful fake database so writes change later reads.
- **Scenario generator** that walks the Procedure Spec and creates cases for every branch, decision boundary and exception, plus realistic variations and anonymised historical cases. Each case carries its expected path and end state.
- **Simulated actors** (LLM personas for customers and approvers, including adversarial ones) and **fault injection** (timeouts, 4xx/5xx, bad data, schema drift).
- **Graders** for outcome (end state), trajectory (followed the SOP path, no skipped approvals), policy (zero unauthorised actions), tool correctness, message quality (LLM judge with a rubric), and cost/latency.
- **Release gates:** high task success, full branch coverage and zero policy violations. Then shadow mode on real traffic, a canary release, and production monitoring. Every real failure becomes a new simulation case.

I used the same method on a Revit-to-DCR compliance pipeline, where building regulations were turned, with experts, into machine-checkable rules traced back to their clauses. Review time fell from days to under an hour.
