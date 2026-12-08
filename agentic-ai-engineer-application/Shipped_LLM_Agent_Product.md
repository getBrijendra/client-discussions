# An LLM / agent product I shipped

> **Question:** Please share a link and explain an LLM or agent product you shipped. What was the architecture (models, agent framework, tool use, RAG)?

---

## 1. Links

| What | Link |
|---|---|
| Product | **Sociali.ai**: https://sociali.ai |
| Case study (my portfolio) | https://brij.neuralarch.workers.dev/work/brandsocial-content-platform/ |
| Related write-up on how I build governed agents | https://brij.neuralarch.workers.dev/writing/governed-agentic-systems/ |

**My role:** CTO, hands-on in the AI features (2024 – 2025). I owned the AI architecture, the multi-agent workflow, and the guardrails and evals that decided what was allowed to reach a customer.

---

## 2. The product in one paragraph

Sociali.ai is an AI social media management platform. A brand connects its accounts once and runs its whole social presence from one place: **understand the brand → plan content → generate posts and videos → check them → review → schedule and publish → listen and measure**. It publishes to **Facebook, Instagram, LinkedIn, Threads and Google My Business**.

The AI does the heavy lifting in the background. The brand team only reviews, edits and approves.

**Outcome:** weekly content output rose **6×** with the same team, and branded video turnaround fell from **days to under 20 minutes**.

---

## 3. Architecture at a glance

| Layer | Choice | Why |
|---|---|---|
| **Models** | **OpenAI** (GPT family) and **Google Gemini** | OpenAI for structured reasoning, planning and copy. Gemini for long-context brand documents, multimodal checks and web-grounded search. Both behind one model gateway, so each agent can be routed to the model that does its job best, with a fallback if one provider fails. |
| **Agent framework** | **LangGraph** | Typed shared state, conditional edges, checkpoints and human-in-the-loop interrupts. Each agent is a node; a router decides which agents run for a given request. |
| **Orchestration pattern** | Supervisor / router + specialist agents, triggered by events | Not every request needs every agent. A new brand triggers onboarding; a new period triggers planning; a failed grader triggers regeneration. |
| **RAG** | Brand guidelines as retrievable context | Logo rules, palette, tone of voice, do's and don'ts, past high-performing posts. Every generated post is grounded in the brand, without re-prompting. |
| **Tools** | Function tools + **MCP servers** | Local events, holidays and festivals for the **country and city** the brand operates in; web search; template engine; media and video tools; social platform APIs. |
| **Quality** | Graders and evals | Every post is scored for brand fit, tone, factual accuracy and platform rules before a human sees it. Fails go back for regeneration. |
| **Human in the loop** | Review queue | Nothing is published without the brand team's approval. |

---

## 4. Architecture diagram

```mermaid
flowchart TB
  subgraph TRIG["Triggers"]
    direction LR
    T1["New brand onboarded"]
    T2["New planning period"]
    T3["Upcoming local event"]
    T4["User request / edit"]
  end

  TRIG --> ROUTER{{"Supervisor / Router<br/>(LangGraph)"}}

  subgraph CTX["Context layer"]
    direction LR
    RAG[("Brand RAG<br/>guidelines, tone, palette,<br/>do's & don'ts, past posts")]
    MCP["MCP servers<br/>local events & holidays<br/>by country and city"]
    WEB["Web search<br/>(OpenAI / Gemini grounded)"]
  end

  ROUTER --> BRAND{{"Brand understanding agent"}}
  ROUTER --> PLAN{{"Content plan agent<br/>themes, formats, cadence"}}

  BRAND --> RAG
  RAG --> PLAN
  MCP --> PLAN
  WEB --> PLAN

  subgraph GEN["Background multi-agent generation"]
    direction LR
    COPY{{"Copy agent"}}
    VIS{{"Visual agent<br/>templates"}}
    VID{{"Video agent"}}
    ADAPT{{"Platform adapter<br/>FB, IG, LinkedIn, Threads, GMB"}}
  end

  PLAN --> COPY
  PLAN --> VIS
  PLAN --> VID
  COPY --> ADAPT
  VIS --> ADAPT
  VID --> ADAPT
  RAG -.-> COPY
  RAG -.-> VIS

  ADAPT --> GR{{"Graders & evals<br/>brand fit, tone, accuracy,<br/>platform rules, safety"}}
  GR -- "fail + reason" --> COPY
  GR -- "pass" --> REV["Human review & edit<br/>(LangGraph interrupt)"]
  REV --> PUB["Schedule & publish<br/>platform APIs"]
  PUB --> LIS["Social listening<br/>mentions, competitors"]
  LIS --> AN[("Analytics")]
  AN -.-> PLAN
```

---

## 5. How each part works

### 5.1 Multi-agent workflow in LangGraph

- **One shared, typed state** carries the brand id, the brand context retrieved from RAG, the plan, drafts, grader scores and review status. Every agent reads from and writes to that state, so agents never pass free-text blobs to each other.
- **A supervisor / router** looks at the trigger and the state and decides which agents to run. Examples:
  - *New brand*: brand understanding agent → plan agent.
  - *New week*: plan agent → generation agents in parallel.
  - *A festival in the brand's city is 10 days away*: plan agent inserts an event-themed post → generation.
  - *User asks "make this more playful"*: only the copy agent and graders run again.
- **Specialist agents**, each with a narrow job and its own allow-listed tools:
  | Agent | Job | Tools it can use |
  |---|---|---|
  | Brand understanding | Read uploaded guidelines, site and past posts; build the brand profile | Document parser, web search, embeddings writer |
  | Content plan | Themes, formats, cadence per platform for the period | Brand RAG, events MCP, web search, analytics |
  | Copy | Captions, hooks, hashtags, CTAs | Brand RAG |
  | Visual | Pick a design template and fill it with text and brand assets | Template engine, brand assets |
  | Video | Composite brand images, footage, AI segments and SVG motion graphics | Video pipeline tools |
  | Platform adapter | Fit each post to each platform's length, format and rules | Platform rule set |
- **Conditional edges and retry loops.** A failed grader routes back to the right agent with the reason (for example "tone too formal" or "exceeds Threads length"), with a cap on retries. After the cap, the post goes to the human with the reason attached, instead of looping.
- **Checkpoints** let long background runs resume after a failure, and let a run pause for days while waiting for human review.

### 5.2 Models

- **OpenAI** for planning, structured outputs (JSON schemas for plans and posts) and copy generation.
- **Gemini** for long brand documents, multimodal checks (does the visual match the palette and logo rules?) and search-grounded answers.
- **Web search** was done through the LLMs' own grounded search (OpenAI and Gemini), so results come back already summarised and cited for the plan agent.
- A **model gateway** abstracts the provider, so each agent's model is a config choice, with fallback and cost tracking per brand.

### 5.3 RAG for brand guidelines

```mermaid
flowchart LR
  A["Brand uploads<br/>PDF guidelines, website,<br/>past posts, assets"] --> B["Parse & chunk<br/>by section: tone, colours,<br/>logo usage, do's & don'ts"]
  B --> C["Embed + metadata<br/>brand_id, section, platform"]
  C --> D[("Vector store<br/>filtered per brand")]
  Q["Agent query<br/>e.g. 'tone for LinkedIn'"] --> D
  D --> E["Top-k chunks +<br/>structured brand profile"]
  E --> F["Agent prompt"]
```

- Guidelines are chunked **by meaning** (tone, colours, logo usage, banned words), not by fixed size, so an agent can ask for exactly the section it needs.
- **Metadata filters by brand id** keep tenants isolated: one brand's guidelines can never leak into another brand's post.
- Alongside the chunks, a **structured brand profile** (palette hex codes, fonts, banned phrases, tone adjectives) is extracted once, so graders can check rules deterministically instead of asking a model.

### 5.4 Tools and MCP servers

- **Local events MCP server:** given the brand's **country and city**, returns upcoming public holidays, festivals, sports and cultural events. The plan agent uses this to schedule timely, local posts (for example a Diwali post for a Mumbai café, or a marathon-weekend post for a gym in that city).
- **Web search tool:** trends, news and competitor context for the plan agent.
- **Template engine tool:** picks a design template and fills it with text and brand assets. We built this before image models were reliable enough for brand-safe social content; every field stays editable by the user.
- **Video tools:** compose brand images, existing footage, AI-generated segments and animated SVG graphics into short branded videos.
- **Platform publishing tools:** Facebook, Instagram, LinkedIn, Threads and GMB APIs, called only **after** human approval.
- MCP gave us one standard interface for these tools, so adding a new data source (for example a new events provider) did not change the agents.

### 5.5 Graders, guardrails and governance

- **Graders** score every post on brand fit, tone, factual accuracy, platform rules and safety. Some are LLM-as-judge with a rubric; others are plain code (length, hashtag count, banned words, palette check).
- **Guardrails in code, not prompts.** "Never publish without approval" and "never exceed a platform's character limit" are enforced by the harness, not requested in a prompt.
- **Human review** is a LangGraph interrupt: the run pauses, the brand team edits or approves, and the run resumes.
- **Tracing** of every agent step, tool call and grader score, so we could debug a bad post back to the exact context that produced it.

---

## 6. Results

| Metric | Result |
|---|---|
| Weekly content output | **6×**, with the same team |
| Branded video turnaround | **Days → under 20 minutes** |
| Off-brand or unsafe posts published | Blocked by graders + mandatory human approval |
| Platforms | 5 (Facebook, Instagram, LinkedIn, Threads, GMB) from one plan |

---

## 7. What I learned

1. **Route, don't run everything.** Triggering only the agents a request needs cut cost and latency, and made failures easy to trace.
2. **The eval suite is the spec.** Defining what a "good post" is (as graders) before tuning prompts made quality measurable and regressions visible.
3. **Structured brand context beats long prompts.** RAG for nuance plus a structured profile for hard rules gave consistent output across thousands of posts.
4. **Local context makes content feel human.** Country- and city-aware events through MCP were one of the features brands noticed most.
5. **Humans approve, agents prepare.** Keeping the final publish step human-owned is what made brands trust the system enough to use it every day.
