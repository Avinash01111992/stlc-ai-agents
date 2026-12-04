# STLC AI Agents — Multi-Agent Software Testing Lifecycle Automation

> A concept implementation of an AI-powered end-to-end testing lifecycle platform, built as a personal architecture and engineering exploration.

This project demonstrates how a system of specialised AI agents can automate the full Software Testing Lifecycle (STLC) — from test case design through test data preparation, script generation, execution and self-healing — with a human engineer in control at every critical decision point.

---

## What it does

A QA engineer types a plain-language request such as *"Automate all test cases for PBI 1234567"*. The system handles everything from that point: reading the work item, designing the test, preparing the data, writing and running the Playwright script, and either healing a failure automatically or drafting a bug report. The engineer approves, edits or stops the work at defined checkpoints; the agents never act autonomously on irreversible operations.

---

## Architecture overview

### 01 · System context

![System context](docs/architecture/01-system-context.png?v=2)

A QA engineer interacts through a **Next.js + CopilotKit** chat UI that streams agent progress in real time (AG-UI protocol). The backend is a **FastAPI** service on port 8089. Agents connect outward to three external systems:

- **Azure AI Foundry** (gpt-5.4) — LLM calls and the hosted Test Design agent
- **Azure DevOps** — work items, test plans, test runs and bug tracking via MCP stdio + REST 7.1
- **Playwright MCP + Test Runner** — browser automation against the target applications

Authentication uses **Microsoft Entra ID**: the engineer logs in once with `az login` and MFA; the resulting token serves all Azure service calls, while a saved browser session (8–10 h freshness) handles SSO into the target apps.

---

### 02 · Layered architecture

![Layered architecture](docs/architecture/02-layered-architecture.png?v=2)

The system is organised into five layers:

| Layer | Components |
|---|---|
| **Presentation** | Next.js API routes, Chat + Streaming Progress, Task Cards (TestCasePicker, TestDataWorkbench, AutomationDataReview, Parameterize, DynamicValues, TextExecutionPanel, TestDesignResults, AppSignIn) |
| **Orchestration** | **Microsoft Agent Framework (MAF)** — Workflow Checkpoint Storage, pause/resume/HITL, Orchestrator + Executor, LLM intent router, shared context memory, Agent Registry |
| **Agent** | MAF-based specialist agents — Test Data Agent, Test Design Agent, Automation Agent, Test Execution Agent, Healer / Bug Drafter / Screenshot Reviewer |
| **Tool & Integration** | Playwright Runner, ADO MCP + REST, Playwright Test MCP, ADO Publisher |
| **Data & Platform** | Azure AI Foundry, Dataset Store (SQLite → Azure SQL), Plans / Scripts / Manifests / Evidence, Azure DevOps |

---

### 03 · Request routing

![Request routing](docs/architecture/03-request-routing.png?v=2)

Every message from the UI passes through the same routing path:

1. Next.js (CopilotKit) → `POST /agui` stream to FastAPI
2. `workflow_factory(thread_id)` creates or resumes the run
3. The **Orchestrator** reads shared context (case, PBI, project, env, version)
4. The **LLM Intent Resolver** classifies the message: `test_design | automation | test_data | execution | general`
5. For a `general` query the orchestrator answers itself; for a specialist query it hands off to the right agent with state saved to a checkpoint
6. The specialist streams progress, cards and approval requests back to the engineer
7. The engineer approves, edits or stops; the decision resumes the workflow
8. The outcome is recorded to context and the ExecutionTracker

---

### 04 · Agent interaction (sequence)

![Agent interaction](docs/architecture/04-agent-interaction.png?v=2)

The sequence diagram above shows a full request lifecycle from the engineer's first message to the final outcome recorded in context.

---

### 05 · End-to-end flow

![End-to-end flow](docs/architecture/05-end-to-end-flow.png?v=2)

---

### 06 · Automation pipeline

![Automation pipeline](docs/architecture/06-automation-pipeline.png?v=2)

The automation pipeline runs in a fixed order with feedback loops at failure points:

```
Orchestrator
  → Test Design Agent      (design gap detected → loops back)
  → Test Data Agent        (approved dataset version + row)
  → Automation Planner + Generator  (generated Playwright spec)
  → Test Execution Agent
        ├─ failure report  → Healer      (repaired script → back to Execution)
        └─ functional fail → Bug Drafter
```

---

### 07 · HITL governance

![HITL governance](docs/architecture/07-hitl-governance.png?v=2)

Three hard rules, enforced system-wide via `shared-instructions/hitl-gates.md`:

| Rule | What it means |
|---|---|
| **Rule 1** | Test Case max state = `Design` — the system never sets a test case to `Ready` |
| **Rule 2** | Code changes only via Pull Request on a new branch — no direct commits |
| **Rule 3** | Bugs drafted, never assigned or prioritised automatically |

Two enforcement mechanisms:

- **Writes to ADO:** exact preview shown to engineer, confirmed before any write
- **Execution and publish:** separate approvals — running a script and publishing its result to ADO are distinct gates

---

### 08 · Authentication

![Authentication](docs/architecture/08-authentication.png?v=2)

Two parallel auth paths run from a single engineer sign-in:

**Azure CLI path** (`az login` + MFA → Microsoft Entra ID → token → Azure CLI cache):
- `AzureCliCredential` → Azure AI Foundry
- `get-access-token` → ADO REST + MCP

**Browser path** (interactive SSO + MFA in browser → target app):
- `storageState .auth/user.json` with 8–10 h freshness → Playwright runs → target business apps via Entra

---

### 09 · Production deployment

![Production deployment](docs/architecture/09-production-deployment.png?v=2)

Production topology on **Azure Container Apps / AKS** (private VNet):

- **Edge:** Azure Front Door + WAF → Microsoft Entra ID SSO + Conditional Access
- **Compute:** Next.js UI container + FastAPI Agent Backend (stateless, N replicas) + Execution Workers (Playwright containers, queue-driven)
- **State & Storage:** Azure SQL / PostgreSQL, Key Vault, Blob Storage (specs/scripts/evidence), Redis / Service Bus (run queue, SSE fan-out)
- **External:** Azure DevOps, Azure Playwright Workspace, target business apps
- **Observability:** Application Insights + OpenTelemetry, Log Analytics + Alerts

---

### 10 · Release flow

![Release flow](docs/architecture/10-release-flow.png?v=2)

```
feature/* branch
  → PR → develop
           ├─ CI: pytest, tsc, Playwright smoke
           ├─ Container build + scan
           ├─ Dev env
           ├─ Test env
           ├─ manual approval
           └─ Prod env
  → release by maintainer → main
```

---

## Tech stack

### AI & Agents
- **Microsoft Agent Framework (MAF)** — open-source SDK and runtime for multi-agent orchestration (.NET + Python); provides the Orchestrator, Executor, Agent Registry, Checkpoint/Resume, HITL gates and shared context memory shown in the layered architecture diagram
- Azure AI Foundry (gpt-5.4) — LLM calls and hosted Test Design agent
- LLM intent router — classifies each message to `test_design | automation | test_data | execution | general` and hands off to the right MAF agent
- MCP (Model Context Protocol) — for Playwright (planning + generation) and Azure DevOps integration
- AG-UI protocol — real-time agent-to-UI streaming (natively supported by MAF)

### Frontend & Streaming
- Next.js, CopilotKit, AG-UI streaming protocol
- Task cards: TestCasePicker, TestDataWorkbench, AutomationDataReview, AppSignIn, and more

### Backend & Orchestration
- FastAPI (Python), workflow checkpoint + pause/resume
- Agent Registry, Executor, HITL gate enforcement

### Test Automation
- Playwright MCP (planning phase — live app exploration)
- Playwright Test MCP (generation phase — spec file output)
- Playwright Runner (execution with screenshot, trace, video capture)
- Self-healing selector repair loop, Bug Drafter for functional failures

### DevOps & Platform
- Azure DevOps MCP + REST 7.1 (work items, test plans, runs, bugs)
- Azure Container Apps / AKS, Azure Front Door + WAF
- Redis / Service Bus for run queue and SSE fan-out
- Azure Blob Storage for specs, scripts and evidence
- Microsoft Entra ID, MSAL, `az login` token chain

---

## Key design decisions

**Why Microsoft Agent Framework (MAF)?**
MAF provides first-class support for human-in-the-loop approval flows, long-running session state, AG-UI streaming and MCP integrations — exactly the patterns this system needs. Its hosted agent support in Azure AI Foundry Agent Service also means the Test Design agent can run in a production-grade, observable environment without custom infrastructure.

**Why HITL at every gate?**
Automated test infrastructure can cause real damage — closing bugs that aren't fixed, publishing incorrect test results, or committing bad scripts to main. Every irreversible action requires an explicit engineer approval. The agents prepare and preview; humans confirm.

**Why MCP for Playwright?**
Splitting planning (Playwright MCP reads the live app to understand selectors and values) from generation (Playwright Test MCP writes the spec) from execution (Playwright Runner runs it) keeps each phase observable and independently restartable.

**Why checkpoint/resume?**
A QA automation run can take minutes. Engineers need to approve a plan, go do other work, come back and trigger execution. Checkpoint storage makes long-running agentic workflows practical.

**Why SQLite locally, Azure SQL in production?**
Local development uses SQLite for zero-setup iteration. Production promotes to Azure SQL / PostgreSQL for multi-replica stateless backends.

---

## Folder structure

```
stlc-ai-agents/
├── docs/
│   └── architecture/
│       ├── 01-system-context.png
│       ├── 02-layered-architecture.png
│       ├── 03-request-routing.png
│       ├── 04-agent-interaction.png
│       ├── 05-end-to-end-flow.png
│       ├── 06-automation-pipeline.png
│       ├── 07-hitl-governance.png
│       ├── 08-authentication.png
│       ├── 09-production-deployment.png
│       └── 10-release-flow.png
└── README.md
```

---

## Status

This repository documents the **architecture and design** of the STLC AI Agents system. It is a concept exploration shared for portfolio purposes. Implementation code is not included.

---

## Author

**Avinash Sadolalu Chandaraju**
Solution Architect · AI Platform Engineering · Forward Deployed AI Engineer

[Portfolio](https://avinash-portfolio.avinashavinu.workers.dev) · [LinkedIn](https://www.linkedin.com/in/avinash-s-c-b07575276/) · [GitHub](https://github.com/Avinash01111992)
